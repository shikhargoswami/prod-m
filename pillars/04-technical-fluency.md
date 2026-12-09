[← Plan](../README.md) · [← Pillar 3](03-solution-design.md) · [Pillar 5 →](05-metrics-and-experimentation.md)

# Pillar 4 (days 13–14) — Technical fluency, including AI

> **Status:** summary lesson. The full level-by-level lesson (like [Orientation](00-orientation.md) and [Pillar 1](01-strategy.md)) is still to be written.

**Atomic truth:** All software is data moving between clients, servers and storage. Every feature costs engineering time, latency, running cost and added complexity. A PM who can't see those costs can't make good trade-offs.

**Build-up**

1. **Anatomy.** Client (app or web) → API → services → database. Add a cache for speed, a queue for work that can wait, and third-party services for what you buy instead of build. Be able to draw this for any app you use.
2. **The cost of a feature.** It depends on the number of systems touched, new data stored, external dependencies and the scale it must handle. Ask your engineers: "What is the hardest part? What would make this 10× cheaper?"
3. **Instrumentation.** If no event is logged, you can't measure the feature. Specify the events and their properties in the PRD, before anyone builds anything.
4. **AI and LLMs.** Know tokens, context windows, latency and cost per call, hallucination, and how evals work. Use AI where the task can tolerate probabilistic answers and has data to learn from. Avoid it where one wrong answer is very costly. Meta now runs an AI product sense round in which candidates build a working prototype live, so build things yourself.
5. **Working with engineers.** You own the *what* and the *why*. Engineers own the *how*. Bring trade-offs to them as questions, not decisions.

**Failure modes:** dictating the implementation. Underestimating integration work. Shipping without instrumentation. Saying "just add AI" with no eval plan.

**Checklist:** For any feature, can you name the systems it touches, the data it writes, the events it logs and its biggest technical risk?

**Drill:** Draw the architecture of a quick-commerce order flow. Write an API contract for your capstone feature. Build a working AI prototype with an LLM API or a no-code tool.

**Bridge:** Once it ships, you need to know whether it worked → [Pillar 5](05-metrics-and-experimentation.md).

## Days 13–14

| Day | Pillar | Learn (input) | Build (output) |
| --- | --- | --- | --- |
| 13 | 4 Technical | ByteByteGo videos on APIs, databases and caching | Architecture sketch, API contract and event-logging spec for the capstone |
| 14 | 4 Technical | Karpathy, "Intro to Large Language Models" | Working AI prototype for the capstone, tested with 3 users |

Resources and links: [the resource stack](../README.md#resource-stack-one-resource-per-skill-no-overlap).
