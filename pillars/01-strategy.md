[← Plan](../README.md) · [← Orientation](00-orientation.md) · [Pillar 2 →](02-discovery.md)

# Pillar 1 (days 2–4) — Strategy: where to play and why you win

By the end of day 4 you can:

- write the revenue equation for any business and find its strongest lever
- size a market from the bottom up
- name the moat a product is building, or admit it has none
- test a strategy's bets with DHM
- trace any backlog item up to the mission

You'll also have a one-page strategy for your capstone and a recorded answer to a strategy interview question.

## The sub-equation

A product survives only if it does four things at once. Each one fails on its own, and being strong in three doesn't save you from the fourth, so they multiply.

```math
\text{Strategy} = \text{Value created} \times \text{Value captured} \times \text{Defensibility} \times \text{Focus}
```

| Factor | The question it answers | What zero looks like |
| --- | --- | --- |
| Value created | Does the product leave users better off than their next-best option? | Nobody switches, however good the launch was |
| Value captured | Does some of that value come back as revenue above cost? | Loved and used, but every order loses money |
| Defensibility | Once it works, what stops others from copying it? | A rival copies it within a quarter, a price war follows, and the margin goes to zero |
| Focus | Is the effort concentrated on a few bets in one arena? | Ten initiatives across every segment, and none reaches critical mass |

**Everyday transfer — opening a tea stall.** Do people want your tea more than the next stall's (value)? Can you charge more than it costs you (capture)? What stops the next stall from copying your recipe? Your corner spot might, because nobody else can have it. And are you selling tea, or tea plus sandwiches plus phone recharges plus SIM cards (focus)?

## Level 0 — The atomic truth: create value, capture some, defend it

**Derivation from scratch**

1. **Willingness to pay (WTP)** is the most a user would pay before walking away to their next-best option. **Cost** is what it costs you to serve them. Value created = WTP − cost.
2. Price splits that value in two. The user keeps WTP − price, which is why they buy. You keep price − cost, which is why you exist.
3. If nothing stops others from offering the same thing, a rival undercuts your price. Prices fall toward cost, and your share, price − cost, goes toward zero. Users still win, but you don't survive.
4. So a product lasts only when all three hold: it creates value, it captures some of it, and a barrier keeps its price above its cost. A better product raises WTP, and a cheaper operation lowers cost, so both widen the value. A moat protects your share of it.

This is Brandenburger and Stuart's "value stick". Every later level of this pillar works on one part of it.

**Worked example — a music subscription** (illustrative numbers)

|  | ₹ a month |
| --- | --- |
| User's WTP (next-best option: the free tier with ads) | 200 |
| Price | 119 |
| Cost to serve (royalties, infrastructure) | 80 |
| User keeps (WTP − price) | 81 |
| Company keeps (price − cost) | 39 |

The catalogue is the core value, and record labels license it to every streaming app. A rival with the same songs can price at ₹99, which squeezes the margin to ₹19. That's why music streaming fights over price and bundles. Netflix-style originals are different: an exclusive show is something a rival *can't* license, so the margin has a barrier.

**Traps**

- Confusing price with value. The price is only where you cut the value in two.
- Thinking "users love it" means you have a business. Love shows value created, not value captured.
- Treating "we were first" as a barrier. Being first is a head start, and only lasts if it builds into one of the moats in Level 3.

**Everyday transfer — a salary negotiation.** Your value to the employer is their WTP. Your next-best offer sets the floor. The offer splits the gap between them, and a rare skill is your moat.

## Level 1 — Money flow: revenue equations and unit economics

Write down how the business makes money before you write anything else. Each term in the equation is a lever, and each lever can be owned by a team.

| Model | Revenue equation | Examples |
| --- | --- | --- |
| Ads | DAU × sessions per user × ads per session × price per ad (CPM ÷ 1,000) | Meta, YouTube, a rewards app paid by brands (Subatone's model) |
| Subscription | Subscribers × ARPU, and LTV = ARPU × gross margin ÷ monthly churn | Netflix, Spotify |
| Marketplace | GMV × take rate, where GMV = buyers × orders per buyer × average order value (AOV) | Swiggy, Zepto, Airbnb |
| SaaS | Accounts × seats × price per seat, grown or shrunk by net revenue retention | Slack, Freshworks |
| Payments | Payment volume × fee rate | Razorpay; UPI apps, where the fee rate is zero |

**Derivation — why LTV = ARPU × margin ÷ churn**

1. Each month a subscriber stays, they leave you ARPU × gross margin.
2. If a fraction *c* of subscribers leaves each month, the average subscriber stays 1 ÷ *c* months. For example, at 5% monthly churn the average stay is 20 months.
3. Multiply the two: LTV = ARPU × gross margin ÷ *c*.
4. Churn is in the *denominator*. Cutting churn from 3% to 2% raises LTV by 50%. A 10% gain in any other input raises LTV by only 10%.

**Worked example 1 — subscription** (illustrative): ARPU ₹300, gross margin 40%, monthly churn 3%, cost to acquire a customer (CAC) ₹1,500.

- Contribution = 300 × 0.40 = ₹120 a month.
- LTV = 120 ÷ 0.03 = ₹4,000. LTV : CAC = 2.7, below the common 3 : 1 rule of thumb.
- Payback = 1,500 ÷ 120 = 12.5 months before a new user has paid back what it cost to win them.
- Better each input by 10%: ARPU → +10% LTV. Churn 3% → 2.7% → +11%. Churn 3% → 2% → +50%. Retention is the lever.

**Worked example 2 — quick commerce, per order** (illustrative): AOV ₹500. Margin on goods 15% plus ad income from brands of 3% of AOV, so 18% in total. Delivery fee ₹20. Cost per order (rider, dark-store operations, packaging, discounts) ₹100.

- Contribution = 500 × 0.18 + 20 − 100 = ₹10 an order.
- Break-even AOV = (100 − 20) ÷ 0.18 ≈ ₹444. At ₹600 the contribution is ₹28, nearly three times as much.
- The rider costs about the same for a ₹300 basket as for a ₹900 one, so AOV is the lever. That explains the minimum order values, the "add ₹X for free delivery" nudges and the push into electronics and beauty.

**Worked example 3 — ads**: 1 crore DAU × 5 sessions × 4 ads × ₹50 CPM ÷ 1,000 = ₹1 crore a day. The term the product team controls is sessions, which is why ad businesses care so much about time spent. Ads per session is a guardrail: raise it and users leave.

**Worked example 4 — value without capture**: UPI payments between people and merchants carry no fee, so a UPI app earns almost nothing at the moment of payment. Payments create a lot of value and capture none of it. The apps use payments to win users and frequent use, then earn from lending, insurance and investment distribution, merchant devices and ads. Wherever the obvious step captures nothing, look for the step that does.

**Traps**

- Treating revenue as profit. Always ask for the contribution margin per user or per order.
- Using blended CAC. Mixing free organic users with paid ones hides what a paid user really costs.
- Calculating LTV on revenue instead of gross margin. That overstates it by the cost of serving the user.
- Assuming churn is flat. Most churn happens in the first weeks, so read retention by cohort ([Pillar 5](05-metrics-and-experimentation.md)).

**Everyday transfer — a gym.** A gym is a subscription business. It pushes annual plans to cut churn, and it earns most from members who rarely come, because they cost almost nothing to serve.

## Level 2 — Where to play: market and segment

**Derivation from scratch**

1. A top-down estimate ("1% of a ₹10,000 crore market") tells you nothing, because the 1% is a guess with nothing behind it.
2. Bottom-up: target users × how often they pay × price. Every term can be checked against a source or tested with users.
3. Narrow the estimate in two steps. **SAM** is the part you can reach with today's product and channels. **SOM** is the part you could realistically win in about 3 years.
4. Choose the segment where the problem is most severe and most frequent, users are able to pay, you can reach them, and nobody serves them well.
5. Ask **why now**. Something must have changed to make this possible or necessary: cheap data after 2016, UPI, new rules, LLMs. If it was just as easy five years ago, find out why nobody has won it.

**Worked example — Subatone, bottom-up** (every number is an assumption to replace with a sourced one in Task 4)

| Term | Assumption | Value |
| --- | --- | --- |
| Indians paying for 3 or more subscriptions or recurring bills | assumed | 3 crore |
| Reachable through app stores and content in year 1–3 (SAM) | 10% | 30 lakh |
| Brand revenue per user per year | ₹10 a month | ₹120 |
| SAM revenue | 30 lakh × ₹120 | ₹36 crore a year |

**Reading it:** if the assumptions hold, ads alone make a small business. The strategy question is how to raise revenue per user. One way is to pick a segment brands pay more to reach, such as high spenders, which is CRED's approach. Another is to earn on the payment itself. Sizing the market raised this question before any more code was written, and that is what market sizing is for.

**Why now, for example:** India's 2021 rules for recurring card payments made banks collect fresh mandates, and many auto-debits broke. Users suddenly had to manage renewals themselves.

**Traps**

- "We only need 1% of a huge market." It's a guess, and it tells you nothing about who to build for first.
- Sizing the whole category instead of the segment you can reach.
- No answer to "why now".

**Everyday transfer.** To decide where to open a coaching class, count the students within reach of the centre and multiply by the fees they pay. "India has 25 crore students" doesn't tell you where to open.

## Level 3 — How to win: moats

Hamilton Helmer's rule in *7 Powers*: a **power** is a *benefit* (you can charge more or spend less) plus a *barrier* (rivals can't copy it). A benefit with no barrier gets competed away, as Level 0 showed.

| Power | Benefit | Barrier | Example | What a PM can do |
| --- | --- | --- | --- | --- |
| Scale economies | Cost per user falls as you grow | A rival must reach your scale while losing money | Netflix spreads each show's fixed cost over its whole subscriber base | Grow volume where costs are fixed |
| Network effects | Each user gets more value as more people join | A rival must close the gap in users | WhatsApp; Swiggy (more restaurants ↔ more diners) | Design for invites; reach liquidity in one city before the next |
| Counter-positioning | A new model beats the incumbent's | Copying it would damage the incumbent's existing business | Zerodha's flat brokerage against full-service brokers' percentage fees | Choose a model incumbents can't copy without hurting themselves |
| Switching costs | You can charge existing users more | Leaving means losing data, habits or integrations | Tally for Indian accountants; Salesforce | Stored history, integrations, workflows |
| Branding | A higher price for the same product | Takes years to build | Apple | Consistency and trust; slow |
| Cornered resource | Preferred access to a valuable asset | Exclusivity | Exclusive sports rights, patents | Rare for a PM; comes through deals |
| Process power | Lower cost or higher quality from how the organisation works | Takes years to copy | Toyota's production system | Rare; operational |

**Aggregation Theory (Ben Thompson).** On the internet, distribution costs almost nothing, so the scarce thing is users' attention. The winner owns the relationship with users by giving them the best experience, and serving one more user costs it almost nothing. Suppliers become interchangeable and come to the aggregator. Google does this with web pages, Swiggy and Zomato with restaurants. In an aggregator market, the demand side is the moat.

**Derivation — why brokers didn't copy Zerodha** (illustrative fees)

1. Say a full-service broker charges 0.3% on a ₹1 lakh trade: ₹300. Zerodha charges a flat ₹20, and nothing on delivery trades.
2. To match, the incumbent cuts its revenue per trade on its *whole existing book* from ₹300 to ₹20, about 93%.
3. New volume can't make up that loss quickly. So each year, not copying is the rational choice for the incumbent, until the newcomer is too big to catch.
4. The barrier is the incumbent's own profit. That is counter-positioning.

**Worked example — is an AI feature a moat?** "We use an LLM to tailor each user's résumé to a job."

- Benefit: yes, users save time and may get more interviews.
- Barrier: no. Any rival can call the same model API next month.
- It becomes a moat when it builds a proprietary loop: you learn which tailored applications got interviews, and that data, which no rival has, makes your tailoring better. That is a data network effect, and it exists only at a scale where the data means something.

**Traps**

- Listing benefits as moats: "first mover", "better UX", "great team", "we use AI".
- Claiming all seven powers. Real companies have one or two.
- Counting a moat you'll only have at scale. A network effect at 500 users is zero.

**Everyday transfer.** A neighbourhood kirana survives the 10-minute apps partly on a cornered resource (its location) and switching costs (the monthly credit account, the *khata*).

## Level 4 — Strategy as a hypothesis: the kernel and DHM

**Richard Rumelt's kernel.** A strategy has three parts:

1. **Diagnosis:** what is really going on, and the hard part at its centre.
2. **Guiding policy:** the approach that deals with that hard part.
3. **Coherent actions:** a few bets that reinforce each other.

Bad strategy is a goal dressed up as strategy ("grow 30%"), fluff, or a list of everything.

**Gibson Biddle's DHM test** applies to each bet. It must *Delight* customers, in ways that are *Hard to copy* and *Margin-enhancing*. Each bet also needs the metric that would prove it worked.

**Worked example 1 — Netflix's bets, through DHM**

| Bet | Delight | Hard to copy | Margin |
| --- | --- | --- | --- |
| Personalisation | Better picks, less scrolling | Needs viewing data and algorithms at scale | Lower churn, and more viewing from the same content spend |
| Original content | Shows you can't get anywhere else | Exclusive: a cornered resource | Owned worldwide, so no licence renewals |

**Worked example 2 — the kernel for Subatone** (an illustration of the format, not a recommendation)

- **Diagnosis:** users underestimate what they spend on recurring payments and get charged for trials they forgot. Brands want to reach heavy digital spenders. But people open a tracking app only about once a month, which is too rarely to sell many ads.
- **Guiding policy:** own the moment just before money leaves the account, the renewal decision, rather than the dashboard.
- **Coherent actions:**

| Bet | D / H / M | Metric that proves it |
| --- | --- | --- |
| Trial-end and renewal alerts with one-tap cancel | D: saves money. H: weak alone | % of alerts acted on |
| Pay recurring bills through the app | D: one place to pay. H: payment history builds switching costs. M: more visits | % of users paying at least 1 bill a month |
| Offers matched to real spend at renewal time ("switch to annual, save ₹X") | D: relevant. H: needs the spending data. M: earns more per offer than generic ads | Offer conversion; revenue per user |

- **We will not:** track all spending, issue credit cards, or build a web version this year.

The three bets reinforce each other. Alerts bring users back at the moment of decision, bill payments make that habit frequent, and both produce the data that makes the offers worth more.

**GEM (Biddle): ordering the bets.** Decide whether this quarter is about **G**rowth, **E**ngagement or **M**onetisation, and rank the three. Bets that don't serve the top one wait. Early products usually put engagement first. Acquiring users into a product that loses them wastes CAC, because LTV depends on churn (Level 1).

**Traps**

- A goal in place of a strategy.
- No "won't do" list. If nothing is ruled out, nothing was decided.
- Bets that don't reinforce each other.
- Letting "hard to copy" pass without naming the barrier from Level 3.

**Everyday transfer — your own career.**

- *Diagnosis:* a BA with strong data skills and no PM title.
- *Guiding policy:* prove PM judgment on your own products and join an Indian unicorn first.
- *Coherent actions:* the capstone, mock interviews, referrals.
- *Won't do:* generic certificates, or applying to big tech now.

That is the README's path, written as a kernel.

## Level 5 — The cascade: from mission to backlog

| Layer | Horizon | Answers |
| --- | --- | --- |
| Mission | Lasting | Why we exist |
| Vision | 3–5 years | What the world looks like if we win |
| Strategy | 1–2 years | The guiding policy and the bets (Level 4) |
| Goals | Year or quarter | The metric for each bet |
| Roadmap | Now / next / later | The order of the bets ([Pillar 6](06-execution-and-delivery.md)) |
| Backlog | Weeks | The work |

**The traceability test.** Each backlog item should trace upward in one line per layer. If it doesn't, either a layer above is missing or the item shouldn't be built.

**Worked example — trace "Add a one-tap cancel link to the trial-end alert" (Subatone illustration)**

- Backlog: one-tap cancel link
- → Roadmap, now: "Own the renewal moment"
- → Goal: 30% of trial-end alerts lead to an action
- → Bet: trial-end and renewal alerts
- → Guiding policy: own the moment before money leaves
- → Vision: nobody in India pays for a subscription they forgot about
- → Mission: make every recurring rupee a conscious choice

Then check downward: if the item ships, should the goal's metric move? If you can't say how, the item is on the wrong goal.

**Traps**

- A vision any company could have written ("delight customers with innovative solutions").
- Firm dates on the roadmap for bets that haven't been tested yet.
- A backlog where most items are stakeholder requests that trace to nothing.

**Everyday transfer — fitness.**

- Mission: stay healthy into old age.
- Vision: run a half-marathon next year.
- Strategy: build an aerobic base and protect your knees.
- Goal: 5 km in under 30 minutes by March.
- Roadmap: this month's plan.
- Backlog: this week's runs.

## Level 6 — Strategy out loud: the interview answer

**Seven steps, in 15–20 minutes**

1. **Clarify the goal.** What is the company trying to achieve now: subscribers, retention, ad revenue?
2. **Market and trend.** What is changing?
3. **Users and segments.** Who is affected, and how?
4. **Capabilities and moats.** Does this play to the company's strengths? Is it hard to copy?
5. **Economics.** Use Level 1's equation, with rough numbers.
6. **Options**, including doing nothing and doing part of it.
7. **Recommend.** Give the risks and the metric that would prove you wrong.

**Worked outline — "Should Netflix go big on live sports?"**

1. *Goal:* Netflix's growth levers now are price, the ad tier and engagement, which reduces churn. Live sports could serve both the ad tier (live audiences command high ad prices) and engagement.
2. *Trend:* traditional TV is declining, sport is one of the last things people watch live, and leagues now sell rights to streamers.
3. *Segments:* sports fans who would otherwise cancel between seasons, and advertisers who want live audiences.
4. *Capabilities:* Netflix has global distribution, recommendations and a strong brand. It lacks long experience of producing live events at scale, and huge live audiences strain streaming. The Paul vs Tyson fight in November 2024 had widely reported buffering. Rights are a cornered resource, but only rented for a term.
5. *Economics:* rights for a season are a fixed cost, repaid through lower churn, ad revenue and new subscribers. Full-season rights to top leagues are sold at auction, and a competitive auction hands most of the value to the league (Level 0: when bidding is competitive, the bidder's margin moves toward zero).
6. *Options:* (a) full-season rights to a major league; (b) marquee events plus sports entertainment, such as one-off fights, holiday games and documentaries like *Drive to Survive*; (c) nothing.
7. *Recommend (b):* events give live ad inventory and cultural moments without paying season-long auction prices. Netflix has largely taken this route, with NFL Christmas Day games from 2024 and WWE Raw every week from January 2025. *Metrics:* 90-day churn of live-event viewers against similar non-viewers; ad prices for live inventory; rebuffering rate. *Risks:* rising rights prices, and one bad stream damaging the brand.

Your answer doesn't need to match what Netflix did. Interviewers score the structure, the economics, and a clear recommendation with a way to test it.

**Traps**

- Saying "yes" within 30 seconds.
- No numbers at all.
- Listing pros and cons without making a decision.
- Not saying what would change your mind.

## Days 2–4 plan

Weekdays, about 3.5–4 hours each. Biddle's episode on Day 2 introduces DHM and GEM. Level 4 makes them concrete on Day 4.

| Day | Learn (input) | Read in this file | Build (output) |
| --- | --- | --- | --- |
| 2 | [Gibson Biddle on Lenny's Podcast](https://www.lennysnewsletter.com/p/gibson-biddle-on-the-the-dhm-product) (1 h) | Sub-equation, Levels 0–1 | Tasks 1–2: revenue equations, unit economics |
| 3 | *7 Powers* summary + Ben Thompson, "Aggregation Theory" (2 h) | Levels 2–3 | Tasks 3–4: moat analysis, bottom-up market size |
| 4 | — | Levels 4–6 | Tasks 5–6: one-page strategy, recorded strategy answer; problem set; checklist |

## Practical tasks

Save each output in `capstone/p01/`.

**Task 1 — Revenue equations (Day 2, 60 min).** For Netflix, Meta, Zepto and Slack, write the equation and mark the term that moved most in the last two years, with a source from earnings or news. Name the team that would own each lever.

| Company | Model | Equation | Biggest lever now | Evidence (with link) | Team that owns it |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

*Done when:* every lever has one real data point with a source.

**Task 2 — Unit economics (Day 2, 45 min).** Run the script below as it is, then replace the numbers with your capstone's best guesses. Write three lines: your LTV or contribution, the input that moves it most, and the one fact you'd need to check first.

```python
"""Unit economics for three business models. Swap in your capstone's numbers."""

def subscription(arpu, gross_margin, monthly_churn, cac):
    contribution = arpu * gross_margin              # rupees a subscriber leaves you each month
    ltv = contribution / monthly_churn              # average life = 1 / churn months
    return {"ltv": ltv, "ltv_to_cac": ltv / cac, "payback_months": cac / contribution}

def per_order(aov, margin_pct, fees, cost_per_order):
    contribution = aov * margin_pct + fees - cost_per_order
    return {"contribution": contribution, "breakeven_aov": (cost_per_order - fees) / margin_pct}

def ads_per_day(dau, sessions, ads_per_session, cpm):
    return dau * sessions * ads_per_session * cpm / 1000

def biggest_lever(fn, base, key):
    """Improve each input by 10% in the good direction; return the input that moves `key` most."""
    worse_if_higher = {"monthly_churn", "cac", "cost_per_order"}
    out = {}
    for name, value in base.items():
        bumped = dict(base, **{name: value * (0.9 if name in worse_if_higher else 1.1)})
        out[name] = fn(**bumped)[key] / fn(**base)[key] - 1
    return max(out, key=out.get), out

s = subscription(arpu=300, gross_margin=0.40, monthly_churn=0.03, cac=1500)
q = per_order(aov=500, margin_pct=0.18, fees=20, cost_per_order=100)
lever, moves = biggest_lever(subscription, dict(arpu=300, gross_margin=0.40, monthly_churn=0.03, cac=1500), "ltv")

assert round(s["ltv"]) == 4000 and round(s["payback_months"], 1) == 12.5
assert round(q["contribution"]) == 10 and round(q["breakeven_aov"]) == 444
assert ads_per_day(10_000_000, 5, 4, 50) == 10_000_000          # ₹1 crore a day
assert lever == "monthly_churn"                                  # churn sits in the denominator

print("subscription:", {k: round(v, 1) for k, v in s.items()})
print("per order:   ", {k: round(v) for k, v in q.items()})
print("LTV moves:   ", {k: f"{v:+.1%}" for k, v in moves.items()})
```

The example numbers print an LTV of ₹4,000, a payback of 12.5 months, ₹10 contribution per order with a break-even AOV of ₹444, and churn as the biggest LTV lever at +11.1%.

**Task 3 — Moat analysis (Day 3, 60 min).** Analyse three companies:

- one Indian consumer company (Zepto or Swiggy)
- one B2B company (Slack, Freshworks or Razorpay)
- Zerodha

For each, name the power or powers, the benefit, the barrier, your evidence, and how the moat could erode, in one paragraph each. Then answer for your capstone: which power could it build by 10,000 users? "None yet" is a valid answer if you say what would create one.

**Task 4 — Bottom-up market size (Day 3, 45 min).** For your capstone, multiply users × frequency × price, with a source or a stated assumption for every number. Narrow it to the SAM, and write the "why now" in two sentences. End with what the number means for the strategy, as in Level 2's reading.

**Task 5 — One-page strategy (Day 4, 90 min).** Copy this into `capstone/p01/strategy.md` and fill it in.

```markdown
# [Capstone] strategy — one page

**Customer:** who, in one sentence
**Job:** the progress they're trying to make
**Diagnosis:** what's really going on, and the hard part
**Guiding policy:** our approach to that hard part
**Why us / why now:**
**Money:** revenue equation and unit economics, with numbers (Tasks 2 and 4)
**Moat we're building:** power, benefit, barrier, and by when (Task 3)

**Bets (DHM-tested)**
| Bet | Delight | Hard to copy | Margin | Metric that proves it |
| --- | --- | --- | --- | --- |

**GEM order this quarter:**
**We will not:** three things
**What would change our mind:**
```

*Done when:* someone reading it could turn down a feature request by pointing at one line of it.

**Task 6 — Recorded strategy answer (Day 4, 45 min).** Answer "Should Netflix go big on live sports?" out loud in 15 minutes, recorded, using Level 6's seven steps. Don't read the worked outline first. Then compare and score yourself, yes or no on each: did you clarify the goal, use numbers, make a decision, and name a test? Redo the weakest step.

## Problem set

Do each with mental math first, then check.

1. A subscription app has ARPU ₹250, gross margin 60%, monthly churn 5% and CAC ₹1,200. Work out LTV, LTV : CAC and payback. Is it healthy, and what is the fastest lever?
2. A quick-commerce player has a goods margin of 16%, ad income of 2% of AOV, a delivery fee of ₹15 and a cost per order of ₹95. What is the break-even AOV, and the contribution at an AOV of ₹550?
3. An app has 20 lakh DAU, 3 sessions a day, 2 ads per session and a CPM of ₹40. What is its daily revenue? Which term should the product team push, and which should it guard?
4. Why do UPI apps in India earn little from payments themselves, and where do they make money instead?
5. Which of these are moats (a benefit plus a barrier)? (a) "We were first." (b) "We have the best UX." (c) Five years of a firm's accounting data stored in your software. (d) "We use a frontier LLM to summarise."
6. Why couldn't full-service brokers simply match Zerodha's pricing?
7. A founder says: "India has 25 crore students. If we get 1% at ₹500 a year, that's ₹125 crore." What's wrong with this?
8. Label each as a diagnosis, guiding policy, coherent action or goal. (a) "Grow revenue 40% this year." (b) "New users churn in week 1 because they never set up their first reminder." (c) "Win by owning the moment before money leaves." (d) "Pre-fill popular subscriptions during onboarding so the first reminder takes one tap."
9. A rewards app has 8% day-30 retention and pays to acquire users. Which comes first in GEM, and why?

**Answers**

1. Contribution 250 × 0.6 = ₹150 a month. LTV = 150 ÷ 0.05 = ₹3,000. LTV : CAC = 2.5. Payback 1,200 ÷ 150 = 8 months. That is below 3 : 1. The fastest lever is churn: cutting it from 5% to 4% gives LTV ₹3,750 and a ratio of 3.1.
2. Margin 16% + 2% = 18%. Break-even = (95 − 15) ÷ 0.18 ≈ ₹444. At ₹550: 99 + 15 − 95 = ₹19 an order.
3. 20 lakh × 3 × 2 = 1.2 crore impressions. 1.2 crore ÷ 1,000 × ₹40 = ₹4.8 lakh a day. Push sessions, which measure engagement. Guard ads per session, since more ads hurt the experience and drive users away. CPM rises with better targeting or a more valuable segment.
4. UPI payments to merchants carry no fee, so the payment step creates value but captures none. The apps use payments to win users and frequent use, then earn from lending, insurance and investment distribution, merchant devices and ads.
5. (a) No: a head start isn't a barrier. (b) A benefit with no barrier, unless it comes from hard-to-copy process power. (c) Yes: switching costs. (d) No: rivals can call the same API. It would become a moat only with a proprietary data loop.
6. Counter-positioning. Matching would cut revenue per trade on the incumbents' whole existing book by about 93%, and new volume couldn't replace that loss quickly. Each year not copying was the rational choice, until it was too late.
7. It's top-down: the 1% is a guess with no segment, channel, frequency or willingness to pay behind it. The arithmetic is right (25 crore × 1% = 25 lakh × ₹500 = ₹125 crore), but the number is meaningless. Replace it with a bottom-up count of one reachable segment.
8. (a) Goal. (b) Diagnosis. (c) Guiding policy. (d) Coherent action.
9. Engagement. At 8% day-30 retention, about 92% of every rupee spent on acquiring users is wasted. Churn is in the denominator of LTV, so fix retention before buying growth.

## Pillar 1 checklist

Tick only what you can do without notes.

- [ ] I can draw the value stick and explain why a benefit without a barrier gets competed away.
- [ ] I can write the revenue equation for ads, subscription, marketplace, SaaS and payments businesses.
- [ ] I can derive LTV = ARPU × margin ÷ churn and explain why churn is the strongest lever.
- [ ] I can find the break-even AOV for a per-order business.
- [ ] I can size a market bottom-up, narrow it to the SAM, and say why now.
- [ ] I can name the seven powers, each with its benefit, barrier and an example, and reject false moats.
- [ ] I can write a strategy kernel and test each bet with DHM.
- [ ] I can trace a backlog item up to the mission.
- [ ] I can give a 15-minute strategy answer with numbers and a recommendation.
- [ ] Tasks 1–6 are committed in `capstone/p01/`.
- [ ] I scored 9/9 on the problem set.

**Bridge to [Pillar 2](02-discovery.md)**

Strategy picks the arena and the bets, but each bet rests on a claim about users: "they forget trials", "they'd pay for fresher jobs", "they'd act on an alert". So far those claims are hypotheses. [Pillar 2](02-discovery.md) tests them against what users actually did, not what they say they would do.
