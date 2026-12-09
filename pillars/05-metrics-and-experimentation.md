[← Plan](../README.md) · [← Pillar 4](04-technical-fluency.md) · [Pillar 6 →](06-execution-and-delivery.md)

# Pillar 5 (days 15–18) — Metrics and experimentation

> **Status:** summary lesson. The full level-by-level lesson (like [Orientation](00-orientation.md) and [Pillar 1](01-strategy.md)) is still to be written.

**Atomic truth:** Every product decision is a bet. A metric is how you find out whether the bet paid off. A number with no counterfactual can't show cause and effect. This pillar is your strongest starting point, because of your SQL, Python and Power BI work.

**Build-up**

1. **North star metric.** One number that measures the value users get and that leads to revenue. Examples: Airbnb nights booked, Spotify time spent listening, a SaaS product's weekly active accounts doing the core action.
2. **Metric tree.** Break the north star into inputs: users × frequency × depth. Then break each of those into levers a team can move. Add guardrails, metrics that must not get worse, such as latency, complaints or cancellations.
3. **Funnels and retention.** Funnel conversion at each step. Retention curves by cohort, which should flatten if the product is valuable. Google's HEART framework covers happiness, engagement, adoption, retention and task success, each with goals → signals → metrics.
4. **A/B tests.** Hypothesis → unit of randomisation → primary and guardrail metrics → minimum detectable effect → sample size and duration → run with no peeking → check sample ratio mismatch → decide. Watch for novelty effects and network effects, where users in different groups affect each other.
5. **Diagnosing a metric drop.** First check data and instrumentation, since tracking bugs are common. Then check whether it is internal (a release) or external (a season, a competitor, an outage). Then segment by platform, region, app version and new versus returning users, until one segment explains it.

**Failure modes:** vanity metrics such as downloads. Twelve "key" metrics. Peeking at test results. Shipping a win that broke a guardrail.

**Checklist:** One north star, a tree of 3–5 input metrics, 2 guardrails, and a test plan with sample size calculated.

**Drill:** Build a metric tree and SQL queries for your capstone. Practice two "metric X dropped 10%, find out why" cases out loud.

**Bridge:** Knowing what to build and how to measure it means nothing if it never ships → [Pillar 6](06-execution-and-delivery.md).

## Days 15–18

| Day | Pillar | Learn (input) | Build (output) |
| --- | --- | --- | --- |
| 15 | 5 Metrics | YC, "How to Set KPIs and Goals" (Cheung) + HEART paper | North star, metric tree and guardrails |
| 16 | 5 Metrics | Udacity A/B Testing, lessons 1–2 | Experiment design with a sample-size calculation |
| 17 | 5 Metrics | Udacity A/B Testing, lessons 3–4 | SQL on a public e-commerce dataset: funnel and cohort retention |
| 18 | 5 Metrics | — | Two out-loud "metric dropped 10%" diagnoses, recorded |

Resources and links: [the resource stack](../README.md#resource-stack-one-resource-per-skill-no-overlap).
