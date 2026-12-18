+++
title = "Praxis Semantic Routing: Choosing the Right Model for the Conversation"
slug = "praxis-semantic-routing"
date = "2026-12-18T00:00:00Z"
author = "Brent Salisbury"
categories = ["AI Research"]
tags = ["Praxis", "semantic-routing", "LLM-routing", "Kubernetes"]
description = "A Praxis prototype uses conversation history to select an eligible model. A recorded Kubernetes demonstration shows the routing decisions and what remains to be measured."
url = "/praxis-semantic-routing/"
draft = false
+++

In my [previous post on Praxis Grid]({{< relurl "/praxis-grid-distributed-ai-inference-routing/" >}}), I looked at how we route inference across clusters, regions, and model-serving infrastructure. There is another decision that happens before much of that networking becomes relevant: which model should actually handle the request?

Suppose we have an internal assistant that answers questions about company documentation, helps developers troubleshoot infrastructure, and occasionally works through fairly complex problems. We could send every request to a large frontier model. That would simplify the application, but a fair amount of that inference would probably be unnecessary. We could also send everything to a smaller model and hope for the best, which is a slightly less expensive way to discover the limitations of smaller models.

The interesting question is whether the infrastructure can make a useful model choice without requiring every application developer to become an expert in the model landscape.

That is what we've been working on with semantic routing in [Praxis](https://praxis.fast). The idea is to use the meaning and context of an inference request as another input to the gateway's routing policy. The application still talks to an inference endpoint, the operator controls which models are available, and Praxis can select a model when automatic selection has been explicitly enabled.

## First, which routing problem are we solving?

There are several different decisions that tend to get lumped together under the name LLM routing:

- **Semantic model selection:** What kind of work is the application asking the model to do, and which eligible model is suitable for it?
- **Provider and site selection:** Where should the selected model run, given policy, availability, locality, and infrastructure capacity?
- **Inference scheduling:** Which particular serving worker should process the request, given the scheduler's view of its replicas and caches?

These are related problems, but I don't think they should all be solved in the same component. The classifier doesn't need to know which GPU is less busy, and the GPU scheduler doesn't need to decide which commercial API a tenant is authorized to use.

<figure><p><img alt="Praxis gateway architecture with an independent classifier and existing backend routing" height="760" src="{{< relurl "/images/posts/praxis-semantic-routing/gateway-architecture.png" >}}" loading="lazy" decoding="async" style="width:100%;height:auto;object-fit:contain;" width="1440"/></p><figcaption>Figure 1 — Classification informs Praxis's model choice. Existing routing and load balancing handle delivery to the selected inference infrastructure.</figcaption></figure>

[Praxis Core](https://github.com/praxis-proxy/praxis) supplies the programmable network proxy, [Praxis AI](https://github.com/praxis-proxy/ai) understands the inference request, and [Praxis Policy](https://github.com/praxis-proxy/policy) provides policy enforcement mechanisms. [Praxis Grid](https://github.com/praxis-proxy/grid) can coordinate eligible inference destinations across sites. The semantic classifier is an independently deployable service that supplies evidence to the gateway, not another proxy through which the generation request travels.

Semantic routing can be useful on a standalone Praxis AI gateway, too. You don't need a distributed inference fleet just to choose between two models.

## Why the conversation matters

One of the first things we noticed when experimenting with semantic routing was how little information a final user message can contain on its own.

Consider two conversations. In one, the user is asking about the capital of Portugal. In the other, the user is asking for an induction proof. Both end with exactly the same sentence: “For this comparison, give me the answer.”

<figure><p><img alt="Two recorded conversations with identical final user messages and different preceding factual and reasoning tasks" height="760" src="{{< relurl "/images/posts/praxis-semantic-routing/conversation-context.png" >}}" loading="lazy" decoding="async" style="width:100%;height:auto;object-fit:contain;" width="1440"/></p><figcaption>Figure 2 — The earlier turns give the identical follow-up two different meanings. These examples come from the Kubernetes qualification fixtures.</figcaption></figure>

If we classify only that final sentence, we have very little basis for distinguishing the two tasks. When the classifier receives the ordered conversation, it has a chance to distinguish a factual lookup from a reasoning problem.

This comes up quite a bit with coding assistants. The latest user message might be “try again,” “fix that,” or “what about the other approach?” It is hard to infer how much reasoning is required if we discard the code, earlier problem description, and prior responses that give those words their meaning.

The pilot uses supported conversation history supplied by the application in a Chat Completions request. It is not a separate conversation-memory system. Praxis does not claim to know messages the application has omitted, and the classifier isn't responsible for storing provider-owned conversations or moving them between models.

## Who chooses the model?

One of the things I wanted to preserve in the architecture is the application's ability to ask for a particular model. If a developer specifies a model, perhaps because the application was tested against that model's output or tool behavior, the gateway should not silently substitute another one just because the prompt looks simple.

There are two selection modes:

- **Respect the client model (default).** Route the requested model using the existing configured routing and authorization behavior. Semantic classification is not needed.
- **Automatic model selection (operator opt-in).** An administrator configures a listener for automatic routing and supplies the model-selection policy. A valid client-supplied model can be replaced according to that policy, or the client can omit the model on this supported path.

<figure><p><img alt="Explicit model routing bypasses classification, while admin-enabled automatic routing consults the classifier" height="650" src="{{< relurl "/images/posts/praxis-semantic-routing/selection-modes.png" >}}" loading="lazy" decoding="async" style="width:100%;height:auto;object-fit:contain;" width="1440"/></p><figcaption>Figure 3 — Existing clients retain control unless the administrator deliberately enables automatic selection.</figcaption></figure>

This is the model-intent design being developed in the [Praxis AI model-selection work](https://github.com/praxis-proxy/ai/issues/2269). In the pilot, automatic selection is restricted to a dedicated listener and a small, validated filter chain. It isn't enabled by sending a special header or a particular prompt.

The request-time flow is roughly:

1. Read the bounded request and establish the caller's identity.
2. Check that the caller is permitted to use automatic selection and disclose the supported conversation content to the classifier.
3. Validate the ordered text history and its input limit.
4. Obtain and validate versioned classification evidence.
5. Map that evidence to an eligible logical model using configured policy.
6. Select a matching backend, commit the effective model to the outgoing request, and dispatch through the existing routing pipeline.

Notice that the classifier is not deciding what the caller is allowed to use. A request classified as REASONING does not suddenly grant the tenant access to a more expensive provider or permission to send its data outside the organization.

## What is actually classifying the request?

There is a distinction between a classifier service and the ML model that runs inside it. We are using a lightweight BERT-family model, MiniLM, for the current classification experiment. The pinned artifact is [cnuland/llm-d-sc-complexity](https://huggingface.co/cnuland/llm-d-sc-complexity/tree/c5f55ef419d268ba843c544dc00988d1e9878044), based on a six-layer MiniLM sentence encoder.

The current model produces a 384-dimensional numerical representation of the supplied text. The classifier compares that representation with labeled examples (anchors) using cosine similarity. In our native implementation, the score for each label is the mean similarity of its three nearest anchors. The four labels are:

- SIMPLE
- MEDIUM
- COMPLEX
- REASONING

The service returns a ranking, not a generation-model name. A score of 0.987 is a cosine similarity, not a statement that the classifier is 98.7% certain that a larger model is required.

<figure><p><img alt="MiniLM encoder and cosine ranking pipeline, with the independent Praxis classifier and optional llm-d service shown separately" height="788" src="{{< relurl "/images/posts/praxis-semantic-routing/classifier.png" >}}" loading="lazy" decoding="async" style="width:100%;height:auto;object-fit:contain;" width="1440"/></p><figcaption>Figure 4 — The encoder and the classification algorithm are distinct from the service that exposes them.</figcaption></figure>

We now have two classifier integrations:

|  | Native Praxis classifier | Optional llm-d classifier |
| --- | --- | --- |
| Runtime | Independent Rust service using Candle | Standalone llm-d semantic classifier |
| Transport | HTTP / JSON through Core's outbound infrastructure | gRPC / HTTP/2 |
| Role | Default adapter for configured automatic routing | Optional adapter for interoperability |
| Result | Ranked complexity evidence | Ranked complexity evidence |

The standalone Praxis semantic-router implementation now has an evidence-only `/v1/classifications` API. The earlier `/v1/decisions` API is preserved for compatibility. The gateway's [native classifier adapter](https://github.com/nerdalert/ai/blob/c4b2b351a2a99b71a9e9a655513cd36cbf471ac1/filters/src/inference/native_classifier.rs) uses a configured Core outbound chain and verifies the classifier artifact identity and response correlation.

The other integration calls the [llm-d Semantic Classifier](https://github.com/llm-d-incubation/llm-d-semantic-classifier), which is independent of the full llm-d inference-serving stack. It was useful in the earlier prototype and remains an option. The native service can use the same pretrained artifact without running llm-d. In other words, MiniLM is not a dependency on a particular inference platform.

The native classifier runs on CPU. The current artifact has a qualified input limit of 256 token IDs, including the serialized role markers and special tokens. We validate that limit rather than silently discard earlier text. That's a meaningful constraint for longer coding conversations; a longer-context classifier is worth evaluating, but merely increasing a configuration limit doesn't make the existing model capable of handling arbitrarily long inputs.

There are also BERT-family classifiers that use a trained classification head rather than anchor similarity. That's an established technique and a useful alternative to evaluate. It has a different score interpretation and may require a different taxonomy or calibration, so it isn't something to claim as already qualified simply because the model architecture is supported by a runtime. I would rather reuse and evaluate existing trained models before building a training pipeline of our own.

## Why an operator might want this

Imagine we have several types of model infrastructure available to an internal assistant:

- A small local model that handles straightforward questions and short summaries.
- A specialized coding model deployed privately for development assistance.
- A more capable model, either self-hosted or provided by an approved external API, for tasks that need more reasoning.

<figure><p><img alt="Example model portfolio with private smaller and specialized models and an approved external frontier model" height="710" src="{{< relurl "/images/posts/praxis-semantic-routing/model-portfolio.png" >}}" loading="lazy" decoding="async" style="width:100%;height:auto;object-fit:contain;" width="1440"/></p><figcaption>Figure 5 — An example of how an operator could place different model tiers. The current pilot uses two static native model destinations, not this entire deployment.</figcaption></figure>

The immediate experiment is a simpler two-tier complexity policy. Task or domain classification, including identifying coding-specialized work, is an extension rather than a capability established by this run.

For an application developer, the benefit is that selecting a serving model doesn't have to be duplicated in every application. The application can send the context it already has, while the platform team manages the routing configuration.

For the operator, there are a few interesting possibilities:

- **Cost:** Serve suitable routine requests locally and reserve paid frontier-model calls for cases where they add value. Local inference is not free; hardware, utilization, power, and operational costs still count.
- **Performance:** Smaller models may have lower inference latency for a given deployment. That has to outweigh classifier overhead and any additional queuing or networking. A lightly loaded external model can outperform a saturated local one.
- **Data governance:** Classify sensitive prompts within infrastructure the organization controls, and permit external model destinations only for authorized work. The classifier itself sees conversation content, so it needs its own access and disclosure controls.
- **User experience:** Preserve the application's familiar API and streaming behavior, while giving harder work access to more capable models where policy and quality requirements permit.

This is where the earlier Grid work becomes relevant. After choosing a model, we may still have several eligible serving sites for it. Capacity, locality, and cache considerations can influence that next decision. We haven't qualified this native semantic pilot combined with every Grid path or translated provider, so I see that as a useful integration direction rather than a demonstrated feature of this particular test.

## What the Kubernetes demonstration shows

We ran the native classifier integration in Kubernetes with two vLLM VCR simulators representing the small and larger model destinations. The classifier used real MiniLM weights; generation was simulated. The [published replay evidence](https://github.com/nerdalert/praxis-tracing/blob/54306c1bab5737d536d7ca52b55acb7a637df654/praxis-semantic-routing/native-demo/public/evidence.json) records the December 7, 2026 run and identifies the native classifier, gateway, Core revision, model artifacts, runtime images, and backend receipts. Its inventory reports zero llm-d components deployed.

Here are the three related conversation cases from that run:

| Request | Leading classification | Cosine score | Model received by backend |
| --- | --- | --- | --- |
| Factual question · full history | MEDIUM | 0.915 | Qwen3-0.6B |
| Math proof · full history | REASONING | 0.987 | Qwen3-1.7B |
| Math proof · final message only | MEDIUM | 0.979 | Qwen3-0.6B |

All three supplied the small model as the client-requested model. The full proof caused the operator's automatic selection policy to choose the larger model, and the final-message-only request omitted the earlier proof turns from the request entirely. That's a useful controlled contrast: the same final words result in different model choices when we give the classifier the earlier context. It does not establish that the smaller model would have failed the proof.

<figure><p><img alt="Recorded native classification scores, model receipts, and progressive streaming timeline" height="795" src="{{< relurl "/images/posts/praxis-semantic-routing/recorded-results.png" >}}" loading="lazy" decoding="async" style="width:100%;height:auto;object-fit:contain;" width="1440"/></p><figcaption>Figure 6 — Actual recorded native results. The classifier is real, while the generation endpoints are simulated. Model names are abbreviated for readability.</figcaption></figure>

There is a fourth case that tests streaming. That request was classified as SIMPLE and routed to the small model, with the backend receipt showing the expected eight-token output limit. The first SSE event reached the client at approximately 93 ms and the terminal event at 233 ms in the recorded exchange. The important thing here is that the gateway delivered an event before the stream completed. These aren't real-model time-to-first-token benchmarks.

The [replay dashboard](https://github.com/nerdalert/praxis-tracing/tree/54306c1bab5737d536d7ca52b55acb7a637df654/praxis-semantic-routing/native-demo) makes this easier to follow. Select a conversation, click **Replay request**, and look at the classifier ranking, highlighted route, and independent backend receipt. The dashboard replays saved results without sending inference traffic. There is no need to have Kubernetes or either classifier running just to inspect that evidence.

The run also used synthetic authorization. The native evidence explicitly leaves production authorization, generation-model quality, native listener rollback, and deployed HTTP/2 sibling-stream cancellation unqualified. The published gateway branch has since advanced; the replay refers to the exact tested revisions, not automatically to every later commit.

## The model-quality question is still open

Semantic routing isn't a new idea. [vLLM Semantic Router](https://vllm-sr.ai/docs/overview/signal-driven-decisions/) uses signals to inform routing policy, [Aurelio Semantic Router](https://github.com/aurelio-labs/semantic-router) provides similarity- and decision-model-based routing, and [RouteLLM](https://arxiv.org/abs/2406.18665) learns model-pair selection from comparative preferences. They are useful references, particularly because complexity and model suitability are not necessarily the same thing.

A coding-specialized smaller model could be a better fit for a particular task than a much larger general-purpose model. A difficult-looking request may already contain enough context to make the next step simple. A very short request can also require a surprisingly capable model.

<figure><p><img alt="Paired generation evaluation compares two actual models on identical held-out tasks" height="660" src="{{< relurl "/images/posts/praxis-semantic-routing/paired-evaluation.png" >}}" loading="lazy" decoding="async" style="width:100%;height:auto;object-fit:contain;" width="1440"/></p><figcaption>Figure 7 — To establish value, compare the actual generation outcomes, not just the classifier's labels.</figcaption></figure>

The next experiment I am interested in is a paired evaluation on real models. Give the same representative conversation to both, assess the answers against predefined quality criteria, and measure what it costs to serve them. Include the classifier overhead, input and output tokens, latency, and failures. Compare automatic routing against always-small, always-large, and simple deterministic policies.

That would give us a better answer to whether the routing policy actually saves money, preserves quality, and improves the user experience. It would also help decide whether we need better calibration, more context, different pretrained classifiers, or a different model-selection objective altogether.

We can make a useful architecture without inventing a new ML algorithm. There is already a lot of good work happening around semantic classification and inference scheduling. Where I think Praxis can contribute is bringing those techniques into a programmable gateway that understands identity, policy, inference protocols, and the networking needed to reach the right serving infrastructure.

## When a router may cost more than it saves

Manifest retired its four-tier router after seeing mixed results in use. Its argument is that the prompt can hide the real work until an agent opens a file or calls a tool. Sticking with one well-tested model can preserve cache reuse and behavior across turns. It can also keep evaluation and debugging simpler. The savings from sending some calls to cheaper models have to cover those costs. [Everyone is building LLM routers, we deprecated ours](https://manifest.build/blog/why-we-deprecated-our-llm-router/)

Giving the classifier more conversation history helps with the ambiguity we showed in the demo. It still cannot see what a tool will discover next. That makes a pinned model with normal cache reuse a baseline the router has to beat. I would compare task completion, total cost including retries and cached tokens, and latency on whole sessions before turning on automatic selection for a workload.

## Where we are going

The immediate goal is a native, independent semantic classifier that can be deployed alongside a standalone Praxis gateway, with optional interoperability with existing classifier services. Model selection belongs to Praxis; the classifier supplies evidence. The generation providers remain independent of the classification technology.

Longer conversation support, broader model capability policies, production identity and disclosure integrations, and stateful continuation are meaningful next steps. Moving an active provider-owned conversation from one model to another is a different problem from classifying the history an application includes in an individual request. I'm not in a hurry to conflate them.

The nice thing about the current experiment is that we can demonstrate a complete path: read the conversation, classify it, choose a model, and verify that the request actually reached that model's configured backend, without requiring the llm-d inference platform or classifier service. The harder question now is how much useful work we can do with that decision.

This is prototype work. The gateway integration is available in the [Praxis AI development branch](https://github.com/nerdalert/ai/tree/feat/semantic-router-native-default); the separate classifier repository is not yet publicly accessible. The [Kubernetes qualification guide](https://github.com/nerdalert/ai/blob/993520f8509f6ea5c3a8ca72a7da2f6b5714ca81/tests/e2e/semantic-routing/README.md#native-classifier-lane) documents how the native path is exercised with the existing `xtask` tooling.

Explore the project at [praxis.fast](https://praxis.fast).
