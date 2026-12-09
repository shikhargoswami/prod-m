[← Plan](../README.md) · [Pillar 1 →](01-strategy.md)

# Orientation (day 1) — What a PM is for

By the end of day 1 you can explain from one fact why the PM role exists. You can say what a PM decides and what they leave to others, and how PMs are judged when they're hired and promoted. You'll also know which product you'll carry through the next 29 days, and you'll have a baseline score on all seven pillars, so Day 30 can show real movement.

## The sub-equation

A product team turns engineering time into value. The PM doesn't write the code, so the PM's value comes from two things: where that time goes, and whether it pays off. Over a quarter:

```math
\text{Team value} = \text{Capacity} \times \text{Focus} \times \text{Hit rate} \times \text{Hit size}
```

| Factor | The question it answers | What zero looks like | Pillars that raise it |
| --- | --- | --- | --- |
| Capacity | How many engineer-weeks actually go into building? | Half of each sprint is lost to unclear specs, rework and changed minds | 4 Technical, 6 Execution, 7 Influence |
| Focus | What share of that time goes to bets tied to the goal? | Every sales request and leadership idea gets a slot, so nothing compounds | 1 Strategy, 6 Execution |
| Hit rate | What share of shipped bets actually move the metric? | Features are built on guesses and most change nothing | 2 Discovery, 3 Design, 5 Metrics |
| Hit size | When a bet works, how much does it move? | A corner of the product nobody pays for gets polished | 1 Strategy, 3 Design |

Every pillar feeds at least one factor. That's why the plan teaches all seven and not only the ones that interviews test most.

**Everyday transfer — a family weekend.** You have two days, a budget and ten ideas. How good the weekend is depends less on how hard everyone works than on what you chose to do, and whether it suited the people going. Someone has to choose on purpose. If nobody does, the loudest person chooses.

## Level 0 — The atomic truth: engineering time is scarce, ideas are not

**Derivation from scratch**

1. A team of 6 engineers works about 12 weeks a quarter: 72 engineer-weeks. After meetings, on-call duty, bugs and leave, about 70% is build time. That leaves roughly 50 engineer-weeks.
2. The list of ideas never runs out. It holds user requests, sales asks, bugs, competitor moves and ideas from leadership. Say there are 40 candidates averaging 5 engineer-weeks each. That is 200 engineer-weeks of demand.
3. 50 ÷ 200 = 25%. Three in four ideas won't be built this quarter whether anyone decides or not. If nobody decides on purpose, the time goes to the loudest voice, the latest request or the easiest task.
4. Ideas aren't equally good, and most don't work. At Microsoft, about a third of experiments improved the metric they were designed to improve. A third made no difference and a third made it worse (Kohavi et al., *Online Experimentation at Microsoft*, 2009). Those were ideas from experienced teams.
5. So a team's value depends far more on *which* ideas get built, and on how quickly it learns which ones worked, than on how fast it builds them. That choice needs one owner, or it gets made by default. That owner is the PM.

**Worked example — same team, same 40 ideas, two PMs** (hit sizes are illustrative)

|  | PM A: builds what's asked | PM B: tests first, sizes bets |
| --- | --- | --- |
| Items built | 10 | 8 (2 slots went on cheap tests that killed weak ideas) |
| Hit rate | 1 in 3 → about 3.3 hits | 1 in 2 → 4 hits |
| Average hit size | +1% on the goal metric | +2% (bets were chosen for size) |
| Quarter's impact | about +3.3% | about +8% |

Same engineers and the same quarter, yet PM B has about 2.4 times the impact. None of the gap came from anyone working harder.

**Traps**

- "The PM is the CEO of the product." The PM has the responsibility but not the authority, because nobody reports to you. The job is deciding, not commanding.
- Judging yourself by output (features shipped, tickets closed). Output measures Capacity × Focus and ignores hit rate and hit size.
- Filling your week with delivery work because it feels productive. Delivery is necessary, but other people can do it. Choosing what gets built is the part only you can do.

**Everyday transfer.** A household's income is its capacity. What the family buys matters more than how cheaply it buys it.

## Level 1 — Decision rights: what the PM owns, and what they don't

The PM's value is the allocation decision, so the PM must own what goes into that decision and nothing that would crowd it out.

| Role | Owns | How the PM works with them |
| --- | --- | --- |
| **Product manager** | Which problem, for whom, and why now. What success means (the metric). What is in and out of scope. The order of the work. Trade-off calls when goals conflict | — |
| Engineering lead / EM | How it's built, estimates, technical quality, the engineers' growth | The PM brings problems and constraints. The EM brings options and costs |
| Designer | The experience and its craft, and usability | The PM brings the problem and evidence. The designer brings solutions |
| Data analyst / scientist | Measurement, analysis, experiment readouts | The PM sets the question. The analyst sets the method |
| Business analyst | Requirements, process maps, specs for a solution someone has already chosen | Often feeds the PM. Documents decisions more than making them |
| Project / program manager | Schedules, dependencies, coordination across teams | Owns *when* and *who*. The PM owns *what* and *why* |
| Product owner (Scrum) | The backlog of one team | In many companies, a narrower PM role: delivery without strategy or discovery |

**The line between BA and PM:** a BA describes a solution well. A PM is accountable for whether it was the right one to build. They may write the same documents, but the accountability is different.

**Why "what and why", not "how"**

1. Engineers know the cost of each implementation better than the PM does. If the PM picks the implementation, it's usually the more expensive one.
2. People who are told *how* stop owning the result. People who are given a problem and a reason bring better options.
3. So the PM sets the problem, the goal and the limits, and the people with the best information choose the how.

**Worked example — "Add a CSV export button" (a request from sales)**

- *BA response:* spec the button: columns, file format, who can use it.
- *PM response:* ask who wants it and what they're trying to do. Sales says three enterprise prospects need to pull data into their BI tool every week. So the job is "get our data into their reporting". The options are a CSV export, a scheduled email, an API or a native integration. The PM chooses by reach, cost and strategy: if enterprise is the strategy, an API may be worth the extra cost. Then the PM defines success, for example 3 deals closed and the export used weekly.

The request was the same. The PM changed the question before answering it.

**Traps**

- Writing the technical design to look technical. Ask questions instead ([Pillar 4](04-technical-fluency.md)).
- Becoming the team's secretary: taking notes and chasing tickets while nobody makes the call on priorities.
- Saying yes to keep stakeholders happy. Each yes is a no to something else, because only 25% of the list gets built.

**Everyday transfer.** At a wedding, the family decides the *what*: budget, number of guests, the feel of the day. The caterer decides how to cook. Tell the caterer how to cook and you get a worse meal from a caterer who no longer cares.

## Level 2 — Outcomes over output

**The chain**

| Output | → Outcome | → Impact |
| --- | --- | --- |
| What the team shipped | The change in user behaviour | The change in business results |
| A renewal reminder 3 days before a subscription charges | More users act before they're charged: they cancel or keep the plan on purpose | Users trust the app and stay longer, so there are more users to show brand offers to |

**Derivation: why judge by outcomes?**

1. From Level 0, most shipped bets don't work: the hit rate is well below 1.
2. If you're judged on output, you're rewarded for shipping the two-thirds of features that change nothing.
3. If you're judged on outcomes, you're rewarded for finding the third that works and for stopping the rest early.
4. So outcomes are the only measure that lines up the PM's incentives with the team's value.

Marty Cagan calls the output-judged team a **feature team**, or feature factory. It gets a roadmap of features and is judged on shipping them. An **empowered team** gets a problem and a metric and is judged on the outcome. Only the empowered team needs a real PM. A feature team needs a project manager.

Ben Horowitz's essay makes the same point through contrasts. Good PMs know the market, the product and the competition in depth. They define the *what*, not the *how*, write clearly, and measure themselves by the product's success. Bad PMs have plenty of excuses. Read the essay today and pick the two contrasts where you are weakest.

**Worked example — turning output goals into outcome goals**

| Output goal | Outcome goal |
| --- | --- |
| Ship onboarding v2 by March | Raise new users' day-7 retention from 20% to 25% by March |
| Build a referral feature | Get 20% of new sign-ups from referrals by the end of the quarter |
| Add 10 more company career sites | Raise the share of weekly users who open at least one job from X% to Y% |

The outcome goal leaves the solution open. Onboarding v2 becomes one bet among several.

**Traps**

- An outcome goal that is really an impact goal, such as revenue. Revenue is too far from the team's levers and too slow to read. Pick a behaviour the team can move within a quarter.
- Vanity outcomes such as downloads or page views. They can rise while nobody gets value.

**Everyday transfer.** A gym plan can be judged by "went 20 times" (output), "can run 5 km in under 30 minutes" (outcome) or "fewer sick days" (impact).

## Level 3 — Kinds of PM, and what changes with level

**Kinds of PM**

| Kind | Users | What the job leans on |
| --- | --- | --- |
| Consumer | The public | Behaviour, habit, experiments at scale |
| B2B / SaaS | The buyer and the user are different people | Sales cycles, admin needs, integrations, contracts |
| Platform / API | Developers inside or outside the company | API design, reliability, documentation |
| Growth | Users moving through a funnel | Acquisition, activation, retention experiments |
| AI | Anyone, served by models whose answers vary | Evals, cost per call, failure handling |
| Internal tools / ops | Employees | Process efficiency, adoption, saving cost |

The BA background (process mapping, SQL, stakeholder work) transfers most directly to B2B, fintech, internal tools and growth or analytics-heavy consumer roles.

**Levels: what changes is how much ambiguity you're trusted with**

| Level | You're given | You decide |
| --- | --- | --- |
| APM / PM I | A problem and a metric | The solution and the scope |
| PM II | A goal for an area | Which problems to solve, and the roadmap |
| Senior PM | An area of the business | The goals for that area |
| Group PM / Director | A business line | Strategy across teams, and who the PMs are |

**Derivation.** A promotion is a bet that you'll decide well with one more level of ambiguity. The company makes that bet when you've decided well at the current level. Evidence of decisions and their results is what moves you up (Level 4).

**Traps**

- Taking a "PM" title where the job is really project management or product ownership (see Level 1's table). Read the job description for decision verbs: *decide, own, prioritise, define success*. Verbs like *document, coordinate, track* point to a different job.
- Comparing salaries by title instead of by level. The README's pay table shows that level drives pay.

## Level 4 — How you'll be judged: evidence

Hiring is a prediction: will this person make good allocation calls here? Interviewers predict from evidence. The closer the evidence is to the real job, the more it counts:

1. You shipped to real users and moved a metric you can name.
2. You wrote a case study on a real product with real data (your capstone).
3. You performed live in an interview (product sense, analytics, strategy).
4. You have courses, certificates and memorised frameworks. This is the weakest evidence, because anyone can collect it.

**The claim formula**

> Owned [problem] for [users]. Chose [bet] over [alternative] because [evidence]. Shipped [what] in [time]. Moved [metric] from [X] to [Y].

**Worked example** (hypothetical numbers; rewrite with your own true facts)

- *BA bullet:* "Gathered requirements and wrote BRDs for a customer-experience transformation programme."
- *PM framing:* "Found in 6 months of ticket data that 38% of support contacts were order-status questions. Recommended self-serve order tracking over hiring more agents, wrote the spec and the success metric. After launch, order-status contacts fell from 38% to 21%."

**Honesty rule:** claim only decisions you made or shaped. "Recommended", "proposed" and "led the analysis behind" are honest and still show judgment. Interviewers probe every claim, and an inflated one fails at the first follow-up question.

**Traps**

- Listing tools (Jira, Confluence) as skills.
- Describing activity ("worked closely with stakeholders") instead of decisions and results.

## Level 5 — Choosing the capstone

The capstone is where each pillar leaves evidence of types 1 and 2 from Level 4. Choose the product that gives you the best evidence in 30 days, not the most impressive idea.

**Scoring: 0–2 on each criterion**

| Criterion | Why it matters |
| --- | --- |
| Real users you can reach this month | Discovery needs 5 interviews by Day 7 |
| Data you can query | Metrics needs funnels and retention from real events by Day 17 |
| You can ship a change by about Day 20 | The case study needs a before and after |
| Relevant to the jobs you want | Fintech, consumer and B2B interviewers look for different things |
| You can discuss it in public | It goes on your résumé and LinkedIn |

**A first read of your three products** (from their READMEs only, so rescore with what you know)

|  | Apply Pie | Subatone | Homie Relocate |
| --- | --- | --- | --- |
| State | Live at applypie.in | MVP built, before App Store launch | MVP |
| Reachable users now | Yes | Not until launch | ? |
| Real usage data | Likely | Not until launch | ? |
| Strongest interview angle | Consumer marketplace, growth | Fintech, CRED-style rewards | Proptech, operations |

The plan in the README suggested Homie or Subatone. Apply Pie wasn't on that list, but it is the only one already live, which settles the two criteria a 30-day plan can't wait for: users and data. Unless you can't reach its users, it's the strongest capstone.

**Traps**

- A brand-new idea. It has no users or data until the second or third week.
- Choosing for the pitch instead of the evidence. "AI for X" with zero users loses to a plain product with 40 real users and a retention chart.

## Day 1 plan

A weekday, about 3.5 hours.

| Time | Do | Output |
| --- | --- | --- |
| 0:00–0:40 | Read this lesson, Levels 0–5 | — |
| 0:40–0:50 | Ben Horowitz, "Good Product Manager / Bad Product Manager" | Your two weakest contrasts, noted |
| 0:50–2:00 | Marty Cagan on Lenny's Podcast, "Product management theater" (1.25× speed) | Three things a feature team does that an empowered team doesn't |
| 2:00–2:30 | Task 1 | `capstone/p00/pm-one-pager.md` |
| 2:30–3:00 | Task 2 | `capstone/p00/jd-teardown.md` |
| 3:00–3:20 | Task 3 | `capstone/p00/capstone-choice.md` |
| 3:20–3:30 | Task 4, then commit | `capstone/p00/baseline.md` |

## Practical tasks

**Task 1 — What a PM does and doesn't do (one page).** Write it in your own words from Levels 0–2. Include 5 things a PM does, 5 things a PM doesn't do, and why each one follows from Level 0. Add one example from your own work where you acted as a PM and one where you acted as a BA. *Done when:* a friend who has never heard of PMs could explain the role after reading it.

**Task 2 — Job description teardown.** Find 5 APM or PM I job posts from Indian product companies (for example Zepto, Swiggy, Razorpay, Meesho, CRED). In each one, mark every verb and sort it into *decide/own* (PM), *specify/document* (BA) or *coordinate/track* (project management). Then map each requirement to a pillar.

| Company | Decide/own verbs | Specify/document verbs | Coordinate/track verbs | Pillars most asked for |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

Finish with one paragraph: which pillars these companies screen for most, and where your evidence is thinnest today.

**Task 3 — Choose the capstone.** Score your candidates with Level 5's table. Write one paragraph on why you chose the winner, and name the user group you'll interview by Day 7.

**Task 4 — Baseline score.** Score yourself 0–5 on each pillar using the Day 30 rubric in the README, with one sentence of evidence for each score. On Day 30 you'll score again and compare. Commit everything with the message "Day 1".

## Problem set

1. A team has 8 engineers, 12 weeks and 65% build time. The backlog holds 30 items averaging 4 engineer-weeks each. What share of the backlog can be built this quarter?
2. Using Level 0's hit rate, if the team ships 15 items, how many do you expect to move the metric? Name two ways to get more value without more engineers.
3. Who owns each task: PM, BA or product owner, or project manager? (a) Write user stories for the new checkout. (b) Decide whether to build checkout or fix search first. (c) Chase the payments team for their API date. (d) Define what success means for checkout v2.
4. The head of sales asks for a custom dashboard for one large client. What do you ask before you say yes or no?
5. Rewrite as an outcome goal: "Launch WhatsApp notifications in Q1."
6. A job description says: "Own the product backlog, write detailed user stories, run sprint ceremonies, coordinate releases." Is this a PM role in Level 1's sense? What would you ask in the interview?
7. Rank this evidence the way a PM interviewer would: (a) a PM certification, (b) a case study of your own product with 40 users and a retention chart, (c) "Worked closely with product and engineering teams" on a résumé, (d) a metric you moved at work.
8. Your baseline gives Metrics a 3 and Influence a 1. If PM impact is a product of the pillars, which one gets extra time, and why?

**Answers**

1. 8 × 12 × 0.65 ≈ 62 engineer-weeks of capacity against 30 × 4 = 120 of demand: about 52%.
2. About 5 (a third of 15). To get more: raise the hit rate with cheap tests before building (Pillars 2–3), choose bets with a bigger possible hit (Pillar 1), and stop losing bets early and move their capacity elsewhere (Pillar 5).
3. (a) BA or product owner, (b) PM, (c) project manager, (d) PM.
4. What job is the client trying to do? Do other customers share that need? What is the deal worth compared with the cost, and what would we drop to build it? Does it fit the strategy (are we going after large clients)? Is there a cheaper option, such as an export or a scheduled report?
5. For example: "Raise the share of new users who come back within 7 days from X% to Y% by the end of Q1." WhatsApp notifications become one bet toward that goal.
6. It's a delivery or product-owner role: it has no problem choice, no metric and no strategy. Ask who decides the roadmap, how success is measured, and what the last PM in the role decided.
7. (d), then (b), with (a) and (c) far behind. (d) and (b) both show real users and results: (d) shows it inside an organisation, and (b) shows ownership from start to finish. (a) and (c) show no decision and no result.
8. Influence. In a product, raising the lowest factor gives the biggest relative gain: going from 1 to 2 doubles impact, while going from 3 to 4 adds a third.

## Orientation checklist

Tick only what you can do without notes.

- [ ] I can derive why the PM role exists from engineering scarcity and a hit rate below 1.
- [ ] I can say what a PM owns and what engineering, design, BA and project management own.
- [ ] I can turn any output goal into an outcome goal.
- [ ] I can tell a PM role from a product-owner or project role by reading its job description.
- [ ] I can write a claim using the formula: owned, chose, shipped, moved.
- [ ] Tasks 1–4 are committed in `capstone/p00/`.
- [ ] I scored 8/8 on the problem set.

**Bridge to [Pillar 1](01-strategy.md)**

Level 0 says the PM decides where scarce time goes, toward the most valuable bets. That leaves a question: most valuable by what measure? For a business, value counts only if users get it, the business keeps part of it as revenue, and rivals can't simply copy it away. [Pillar 1](01-strategy.md) derives that measure and turns it into a strategy.
