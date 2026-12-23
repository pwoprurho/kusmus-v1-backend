# Kusmus AI — Current Product State

> Status note: this document records the product direction confirmed by the Kusmus team on 23 December 2026. It supersedes older descriptions in this repository wherever they conflict with the current workstation implementation. This repository is a historical/public backend snapshot and is not a complete representation of the current Android application.

## Product direction

Kusmus AI is being developed as a private, offline-first, mobile AI experience. Its goal is to make useful intelligence more accessible while keeping users in control of their data and infrastructure. The product is guided by human augmentation and hybrid intelligence, not human replacement.

## Confirmed changes from the older backend snapshot

The following components or integration patterns from the earlier architecture are no longer part of the current workstation implementation:

- **Federated Hive:** removed.
- **Speech-to-text (STT):** removed.
- **Hosted model/API integrations:** removed. The current direction avoids dependence on third-party hosted model APIs and cloud-model providers.
- **User-controlled infrastructure:** where cloud compute is used, the intended model is for users to connect to and operate their own self-hosted infrastructure rather than depend on Kusmus-operated model APIs.
- **Python execution:** the Python execution server has been sandboxed.
- **Conversation context:** long conversation histories were not continually included on constrained devices because the growing context imposed significant computational and latency costs. This was a resource-management trade-off, not an intentional decision to omit conversational continuity.

## Engineering implications

### Context and conversation continuity

The product needs to balance useful continuity against the memory, compute and latency limits of mobile hardware. Potential areas for further engineering include:

- Maintaining a bounded recent-message window.
- Summarising older conversation segments into compact checkpoints.
- Retrieving only relevant prior context when needed.
- Managing context according to a measured token and memory budget.
- Keeping explicit user-visible controls for clearing or retaining conversation data.

These are investigation directions, not claims that every mechanism is already implemented.

### Inference runtime research

Kusmus is evaluating ways to improve local inference efficiency on mobile devices. One research question is whether an efficient runtime can combine the performance characteristics sought from LiteRT-class execution with support for GGUF model files.

A GGUF-compatible engine is an exploration, not an implemented or validated Kusmus component. Any future runtime decision should be benchmarked on target devices for:

- Time to first token (TTFT).
- Sustained generation speed.
- Peak RAM and memory pressure.
- Model compatibility and quantisation support.
- Startup time, thermal behaviour and battery use.
- Tool-calling and Python execution overhead.
- Offline reliability and user control.

The aim is not to build a runtime for its own sake. It is to choose or develop the smallest reliable inference layer that meets the product's privacy, performance and compatibility requirements.

## Source-of-truth caution

The older server-side files and deployment configuration in this repository describe an earlier stage of Kusmus development. They may contain integrations and components that have since been removed from the current workstation implementation. Do not infer that a component is active in the current product solely because it appears in this repository.

Before changing runtime behaviour, security boundaries or application architecture, verify the relevant current source files and test on the target Android device.

## Research framing

The current research direction is:

**“Breaking the Intelligence Barrier: Towards Universal, Offline, Agentic Hybrid Intelligence.”**

This framing connects local inference, agentic workflows, resource-constrained computing and human-AI collaboration.
