# Prompt playbook: briefing Claude on Apply Pie

Every prompt given to Claude while building Apply Pie (2 Nov – 9 Dec 2026, 129 messages over 4 sessions), each one
rewritten so Claude can act on it the first time. The rewrites keep your intent and add only what Claude had to
guess or ask about.

How to read it: **§1** shows the patterns that cost the most time. **§2** is a template to copy. **§3** is a block of
standing rules: put it in a `CLAUDE.md` file once, and the routine prompts can stay short. **§4** goes prompt by
prompt, in order.

Passwords, email addresses and server IPs in the original prompts are replaced with `[redacted]`.

---

## 1. Patterns that cost the most time

| # | Pattern | How often | What it cost | Fix |
|---|---|---|---|---|
| 1 | **The same standing rule typed again**: "deploy to prod", "push to github", "update the docs" | ~30 of 129 prompts | A round trip each time, and a deploy could land mid-search (4 Dec: the 17:00 email was lost to a deploy) | Write the rules once in `CLAUDE.md` (§3). Then "deploy to prod" is enough, and Claude checks the timing itself |
| 2 | **No "done when"** ("update UI/UX", "make it fast", "fix that") | ~20 | Claude picks a scope; you find out at review whether it matched | Add 1–3 checks you'll use to accept the work |
| 3 | **Several big asks in one message** (25 Nov landing page: landing page + behavioural design + rewording everything + repositioning + analytics + admin metrics) | ~8 | Long turns, and parts get thinner treatment | Number the asks and say which comes first, or send them one at a time |
| 4 | **Symptom without the facts** ("site can't be reached", "I haven't received the 5PM email", "the website is slow") | ~10 | Claude has to collect time, user, page and environment before it can debug | Say **who, which site (dev/prod), when (IST), what you saw, and what you expected** |
| 5 | **Environment not named** (dev or prod?) | ~10 | Changes went to dev while you were checking prod, or the other way round | Start with `[dev]` or `[prod]` |
| 6 | **"Do all 3" / "fix 1, 2, 3" after a list** | 9 | Fine, since Claude knows the list. What was missing was the next step: deploy or not, and which of its recommendations to skip | Add the follow-on: "…then deploy to prod after 19:00" |
| 7 | **Secrets in the chat** (a new password typed in plain text) | 1 | The password now sits in the transcript | Never paste secrets. Use "Forgot password" or ask Claude for a command you run yourself |
| 8 | **Asking for a decision without your constraint** ("can we switch to the earlier implementation?") | ~5 | Claude has to guess what you'd trade away; you clarified later ("I don't want any trade-off where I'm losing any job") | State the non-negotiable up front |

The prompts that worked best already had the shape below: the 4 Dec diligence prompt (role, sections,
"say UNKNOWN"), and the 5 Dec "search 2 hours earlier so each user gets an email at 1900" (goal plus constraint).

---

## 2. The template

Use all six lines for new work. For quick follow-ups, Goal and Done when are usually enough.

```text
Goal:        <the outcome for users or for you, one sentence>
Context:     <what exists now / what you saw / why now; links, screenshots, error text>
Task:        <what to build or answer; numbered if more than one, in priority order>
Constraints: <must not / must keep: environments, costs, legal, data loss, timing>
Done when:   <1–3 checks you will use to accept it>
Deliver:     <where the result goes: dev, prod, docs/*.md, a reply; and whether to push or deploy>
```

For a **problem report**, use this shorter form:

```text
[prod] <who>, <when IST>: I expected <X>, I saw <Y>. <screenshot/error>. Find the cause, fix it on dev, tell me before deploying.
```

---

## 3. Standing rules to put in `CLAUDE.md` (write once, stop repeating)

Claude reads a `CLAUDE.md` file at the repo root at the start of every session. Each rule below replaces a prompt
you've typed several times.

```markdown
# Working rules for Apply Pie

## Environments
- Build and test on dev first (make deploy-dev). Deploy to prod only when I say "deploy to prod".
- Never deploy to prod between 17:00 and 19:00 IST or while a search is running. If I ask then, tell me and
  deploy right after the 19:00 emails.
- Prod and dev have separate databases. Say which one any number comes from.

## After every change
- Run the tests and lint. Add a test for new logic.
- Commit on dev and push to GitHub. Merge to main only when deploying to prod.
- Update the docs affected (README, docs/product-overview.md changelog, docs/interview-prep.md fact sheet).
- Customer-facing feature: add an entry to config/announcements.yaml (What's new card + email). Don't send it;
  I send from /admin.

## Product rules
- Never trade away jobs for speed. Any change that could miss a job needs my approval, with numbers.
- Every user's email arrives at their set time (default 19:00 IST).
- Privacy: no new tracking of IPs or personal data without asking me.

## How to report back
- Plain English, short. Lead with the answer. Times in IST.
- When you give options, number them, recommend one, and ask me once.
```

After this, "deploy to prod" on its own is a complete prompt.

---

## 4. Every prompt, rewritten

Format: **original** → **better** → *why*. Short replies that answered a direct question from Claude ("done",
"saved", "yes", "it printed 2") were already right and are grouped at the end of each phase.

### Phase 1. Build the agent (2 Nov)

**1.1 The first brief**
> I want to create job search agent and a hosting website. Task: 1. Input: Job role, years of experience. Everyday
> at 7 PM-search the company official sites for that role and experience within +-6 months(only)… Send an excel
> sheet on mail… Automated linkedin message format for referral… priority… jobs posted within 1/2 day… find a way to
> get around [blocking]… top 50 companies in india that has business analyst /product manager role.

```text
Goal: a web app that emails me, every day at 19:00 IST, an Excel sheet of NEW jobs from company career sites
that match my role and experience, so I can apply early and ask for referrals.

Inputs (per user): job role(s), years of experience.

Rules:
1. Experience match: the job's range must include my years ± 6 months. Skip jobs with no range? -> ask me.
2. Only jobs never sent before (yesterday's jobs never appear again).
3. Sort: jobs posted in the last 12 hours first, then newest first.
4. Columns: role, company, location, posted date, job link, a short LinkedIn referral message (3 lines:
   who I am, my experience in one line, the job link).

Sources: official career sites only (no LinkedIn/Naukri scraping). First list: the top 50 companies in India
hiring Business Analysts and Product Managers; put the list in a config file I can edit.

Blocked sites: use public job APIs (Workday, Greenhouse, Lever…) first; a real browser only as a fallback.
Do not break terms of service or get around login walls.

Done when: one manual run produces the sheet and emails it to me; the 19:00 schedule is set; a README says
how to run it.
Ask me before you start if anything above is unclear.
```

*Why: it splits the five rules into separate lines, adds output columns and the sort order, sets the
"get around blocking" limit (legal APIs before a browser, no evasion), and says when it's finished.*

**1.2**
> site can't be reached

```text
[local] http://localhost:8000 shows "This site can't be reached" in Chrome. The server was started with
<command>. Find why and fix it, then give me the URL that works.
```

*Why: give the URL, the browser and how you started it, so Claude can skip guessing.*

**1.3**
> configure email sending

```text
Set up email sending for the daily report. Use Gmail with an app password for now (I'll paste it into .env
myself; don't ask me to paste it in chat). Tell me which .env variable names to set, then send me a test email.
```

**1.4 New features**
> i want to add functionalities. Create: 1. Jobs applied for separate tab 2. Login and account 3. Companies tab
> and a way to add additional companies… system first checks if its' site is reachable and jobs can be pulled…
> notifies user, then only adds in the pipeline

```text
Add three features, in this order:
1. Accounts: sign up / log in with email + password; each user has their own roles, jobs and settings.
2. "Applied" tab: I mark a job as applied (from the email link or the jobs list); it shows company, role,
   date applied, status I can edit.
3. Companies tab: list of tracked companies + "Add company" (name or careers URL).
   On add: test that jobs can be fetched. Success -> add to the next search and show "Added, N jobs found".
   Failure -> don't add, show why.
Done when: two test accounts don't see each other's data, and adding one working + one broken company
shows both messages.
```

*Why: one line of behaviour per feature, plus a test that proves the accounts are kept separate.*

### Phase 2. Hosting on Oracle (2 Nov)

**2.1**
> host it for free

```text
Host it for free with no time limit: 24/7, the scheduler must run at 19:00 IST, data must survive restarts,
and a Chrome browser must run for the blocked sites. Compare 2–3 options (limits, sleep, RAM) in a table,
recommend one, and give me step-by-step setup for it.
```

*Why: "free" hosts differ in whether they sleep and how much memory they give; this app needs a scheduler that
never sleeps and room for Chrome.*

**2.2**
> give another easy and free option and setup host there

```text
<Option X> doesn't work for me because <reason>. Pick the next best free option with the same requirements
(always on, persistent disk, enough RAM for Chrome) and walk me through setting it up, one click at a time.
```

**2.3 Oracle console errors** (`Shape VM.Standard.E2.1.Micro is not valid for image…`, `Out of capacity for shape
VM.Standard.A1.Flex…`)

```text
Creating the Oracle instance failed with: "<exact error>". Screen: Compute > Instances > Create.
Settings I chose: shape <…>, image <…>, AD <…>. What should I change? Give the exact fields.
```

*Why: pasting the error was right. Add the settings you chose so Claude can see the mismatch (an x86 shape with
an ARM image).*

**2.4 Console navigation** ("how do i add ingress rules", "where's public ip", "how to go to tab and fetch public
id from here")

```text
I'm on <page name / screenshot>. I need to <open port 80/443 | find the public IP>. Tell me where to click from here.
```

*Why: add the page you're on or a screenshot, so Claude can give directions from there.*

**2.5**
> ip: [redacted] / give live site

```text
The server's public IP is [IP]. Finish the deployment and give me the live URL once it loads over HTTP from my
phone (not just from the server).
```

### Phase 3. Dev/prod, domain, name (3 – 22 Nov)

**3.1**
> when i log out. give option to create account apart from login. Also create a separate env for dev and prod… git
> and version control… Consider yourself a full-stack engineer. Give me a list of features/dev approach missing…

```text
Act as the lead full-stack engineer. Three separate things:

1. Bug: after logging out, the page offers only "Log in". Add "Create account" too.
2. Set up dev and prod as separate deployments (separate URLs and databases) on the same server, with git:
   main = prod, dev = dev branch. One command each to deploy.
   Done when: a change on dev is visible on the dev URL and not on prod.
3. Review only, no build yet: list what's missing (security, tests, backups, monitoring, CI…) as a table of
   item | why it matters | effort S/M/L | priority. Recommend the top 5.
```

*Why: the message mixed a bug, an infrastructure task and a review. Split, each has its own finish line, and the
review doesn't trigger a build.*

**3.2**
> I want to have a domain for this for free/100 rupees. give the steps to do that

```text
I want a domain for ≤ ₹100/year for the first year (renewal price matters too). Compare 3 registrars that sell
.in / .xyz / similar in India, then give steps for the cheapest: buy, point DNS at [server IP], HTTPS.
```

**3.3**
> i want to change name for this. List down cool names double entroges

```text
Suggest 15 names for this product: short (≤ 10 letters), easy to say for Indian users, playful (puns or double
meanings like "ApplyPie"), with an available .in or .com domain where you can check. Table: name | meaning | domain.
```

**3.4**
> change it to applypie

```text
Rename the product to "Apply Pie" (one word in the domain: applypie). Change it everywhere users see it: site
title, emails, Excel file name, README. Keep code module names as they are.
```

*Why: it says whether internal names change too. Renaming code modules is a large, risky diff for no user benefit.*

**3.5**
> i have these records, what should i do from here

```text
[screenshot of the registrar's DNS page] I bought applypie.in. Tell me which records to add/delete so that
applypie.in -> prod and dev.applypie.in -> dev, with HTTPS.
```

**3.6 UI/UX**
> what are the best ui designs what would look cool in the website. Update it's UI/UX w.r.t those designs

```text
Redesign the UI. Audience: Indian job seekers, mostly on phones.
1. Show me 3 design directions (e.g. clean/Apple-like, bold, dense dashboard) with one screenshot each of the
   jobs page. I'll pick one.
2. Then apply it to every page: one color palette, type scale, spacing, buttons, empty states, mobile layout.
Must keep: all current features and URLs.
Done when: every page passes on a 375px-wide phone and in dark mode, with contrast ≥ 4.5:1.
```

*Why: "cool" means nothing on its own. Choosing a direction first avoids redoing the whole site.*

### Phase 4. Product and growth (25 Nov)

**4.1**
> I want to add companies list for international hiring… like agoda. Add a minimum of 50 companies that hires from
> India and support relocation

```text
Add ≥ 50 companies outside India that hire from India AND offer visa + relocation (e.g. Agoda). Only include a
company if you can cite a source (careers page or job post mentioning relocation/visa). Each must pass the
fetch test. Users choose "India", "Abroad (with relocation)" or both in Settings.
Done when: the list is in companies.yaml with a source link per company, and a test search returns jobs from ≥ 40.
```

**4.2 Product doc**
> as a product manager, give me doc on everything about this project-what it is, how it works, system design, user
> journey flow. Create a docs folder and create an md file

```text
Write docs/product-overview.md for a new PM or engineer joining the project.
Sections: problem & users, what it does, user journey (Mermaid diagram), system design (components,
data flow, schedules), data model, key decisions and why, limits, roadmap.
Facts only from the code; mark anything unverified. Keep it under ~15 pages.
```

**4.3**
> push changes to github. Update all the necessary things. Deploy the changes to production. Before it, create a way
> to optimise storage. Like after sending email, delete the excel sheet…

```text
1. Storage: delete each Excel report after it's emailed (keep the latest per user for re-download). Also tell
   me what else grows without limit (logs, DB tables, browser cache) and add cleanup for each.
   Done when: a test shows reports are deleted after sending.
2. Then update README/docs, push to GitHub, and deploy to prod.
```

*Why: it puts the order (storage first, then ship) in the list and says what proves the cleanup works.*

**4.4 Admin dashboard**
> Can i have an admin login and dashboard also… how many people came, created account and all the important
> analytics…

```text
Add an admin dashboard at /admin, only for admin accounts (make [my account] admin).
Show, with daily trend for the last 30 days:
- Funnel: visitors -> sign-ups -> confirmed email -> first email received -> active in last 7 days
- Retention: users who opened the email / clicked a job in week 1, 2, 4
- Search health: last run time, duration, companies failed
Privacy: count visitors without storing IPs or personal data.
Done when: the numbers on /admin match direct DB queries for one day.
```

*Why: it names the metrics. "All the important analytics" leaves Claude to choose them.*

**4.5 Landing page + startup positioning**
> Create a landing page with best possible UI/UX design principles (take apple.com reference)… Consider user
> behavioural design, flow on this page and everywhere else… update the wordings… this is not just for "PM and
> Business Analyst jobs"… make this into a startup and scale it. Integrate analytics everywhere… in admin dashboard

```text
Context: Apply Pie is becoming a startup for all job seekers, not just PM/BA roles.
Do these in order, and show me 1 before starting 2:
1. Landing page (first page for new visitors). Style: Apple-like: big headline, one message per section,
   lots of white space. Sections: promise, how it works (3 steps), sample email, FAQ, sign-up CTA.
   One CTA only: "Get my first jobs email".
2. Copy everywhere: remove "PM & BA only" wording; use the same voice (short, friendly, second person).
3. Analytics: track landing view -> CTA click -> sign-up step reached -> completed; show this funnel in /admin.
4. Update all docs for the broader positioning.
Done when: a new visitor on a phone can go from landing to signed-up in under 60 seconds.
```

*Why: this was six projects in one message. Ordering them with a review after step 1 keeps the design
choice yours.*

**4.6 Admin access** ("I don't see a way to login as admin… Where is it?", "i am logging in with [redacted], it's
not showing admin under that. I want this account as admin", "remove [name] as admin")

```text
[prod] I log in as [my account] and see no "Admin" link. Make [my account] the only admin on both dev and prod,
and remove admin from every other account. Tell me where the admin link appears.
```

*Why: one prompt covers the whole intent ("only me"), so three messages become one.*

**4.7**
> is the admin/analytics or other data separate for production and dev?

Already a good question. Keep it as is.

**4.8 Security**
> is production site public? Make it restricted for now, i don't want anyone to steal, do we have privacy and
> security design principles implemented?

```text
1. Restrict prod for now: only people with an access code (that I give out) can see anything beyond the
   landing page. Search engines must not index it.
2. Review only: check security and privacy against OWASP Top 10 and India's DPDP Act. Table: risk | where |
   status (done / missing) | fix. Then fix anything high-risk on dev.
```

**4.9 Small UI asks** ("add dev to the heading for dev site", "add an option for 'forgot your password' and deploy…")

These were already clear. The only addition: say where. For example, "Show a 'DEV' badge in the header and the tab
title on the dev site only."

**4.10**
> Change the email UI/UX and make it consistent with the design principles of the website

```text
Restyle the daily email to match the site (colors, type, buttons). It must render correctly in Gmail web, Gmail
app (Android) and Outlook; table-based layout, inline CSS, dark-mode safe, readable with images off.
Send me a test email to approve before shipping.
```

### Phase 5. GitHub, passwords, visitors (26 Nov)

**5.1** "publish to github and attach link" / "push changes for this folder 'find-me-a job' to github"

```text
Push this repo (find-me-a-job) to GitHub as a PRIVATE repo named applypie. Make sure .env and data/ are in
.gitignore and no secret is in the history. Give me the link.
```

*Why: it sets public or private and adds a check for secrets. Both matter before the first push.*

**5.2**
> update the password to "[redacted]" for [redacted] in both dev and prod

```text
I need to reset my password on dev and prod. Give me a one-line command to run myself that prompts for the
new password (so it never appears in chat or logs).
```

*Why: a password typed in chat stays in the transcript. Change that password now if it's still in use.*

**5.3**
> how is visitors showing as 101 in the admin in production? It's not live. Can you tell me how are they coming to
> this site. And who are they

Already a good prompt: it has the number, the surprise and two questions. You could add: "Don't change any
tracking to find out; ask me first."

**5.4** "do all 3" → "go ahead in production"

```text
Do 1 (don't count gate-only / scanner visits) and 3 (no-index the gate page). Do 2 (access logs) only for 3 days
and only if it fits the privacy page; otherwise skip it. Test on dev, then deploy to prod.
```

*Why: Claude recommended 1 and 3, not 2. Saying yes to "all 3" switched on IP logging without anyone weighing
the privacy trade-off.*

### Phase 6. Companies, scheduling, audit (30 Nov)

**6.1**
> Add more product, startup and international companies. Atleast 100

```text
Add ≥ 100 companies: about 40 Indian product companies, 40 Indian startups (Series B+), 20 abroad with
relocation. Each must have a public job API we already support (Workday, Greenhouse, Lever, Ashby,
SmartRecruiters) and pass the fetch test. Skip any that need the browser. Report: added / skipped and why.
```

*Why: it gives the split and a quality bar. Without them, the slow browser-only companies would have been added
along with the rest.*

**6.2**
> Configure the search before the configured time so that it gives the list exactly at the configured time

Good: it states the goal. Add the constraint you cared about later: "The email must arrive at the user's set time,
even if the search is slow. Tell me how much head start you need and why."

**6.3**
> /ponytail-audit → fix everything

```text
Fix 1–9 from the audit. Skip 10 (removing the dependency) until after the 19:00 run. One commit per finding,
with a test for each bug fix. Then deploy to dev.
```

*Why: "fix everything" also took in the large deletions. Name the order and anything you want left out.*

**6.4**
> switch Gartner to Workday

```text
Gartner uses Workday now (careers URL: <url>). Switch its source to Workday and confirm it returns India jobs.
```

**6.5 Understanding questions** ("'None of the companies added by users rely on the headless browser anymore…'
what does it mean relative to previous setup", "how each company is searched? Aren't they blocking the automated
search?")

Good questions. They work better as one request with a format:

```text
Explain how each company is searched today, for a non-engineer: a table of source type | how many companies |
how we fetch | do they block us? | what we do when blocked. Then what changed from the old setup, in 3 bullets.
```

**6.6**
> is there a legal problem if i start this startup in india?

```text
I plan to run Apply Pie as a startup in India (free now, paid later). What legal risks exist in: scraping
career sites (ToS, IT Act), personal data (DPDP Act 2023), email (consent/spam), company registration, payments?
Table: risk | how serious | what to do now | needs a lawyer? Say "not legal advice" once.
```

**6.7**
> give a whatsapp message to send to my friends to try it and see if it helps them

```text
Write a WhatsApp message (≤ 80 words, casual, Hinglish OK) inviting friends who are job hunting to try Apply Pie
free. Include: what they get, the link, the access code [code], and one ask: reply with feedback after 3 days.
Give 2 versions: one for close friends, one for a college group.
```

**6.8**
> does it show "search is running" in every account even when it's triggered from one account? → yes

Good question, and a good "yes". Add the next step if you wanted it: "Yes: build it, test on dev, deploy to prod."

**6.9**
> can we connect gmail app to see the roles they have applied and auto-fill the applied tab everytime?

```text
Idea check only, don't build: auto-fill the Applied tab by reading users' Gmail for application confirmations.
Cover: Google API scopes needed, Google's verification process and cost for restricted scopes, privacy risk,
accuracy, effort. Recommend yes / no / a simpler alternative (e.g. forward-to-address).
```

*Why: "can we" can be read as "build it". Saying "idea check" keeps it to a review.*

### Phase 7. Docs, monetisation, announcements (1–2 Dec)

**7.1** "update the docs and push it to github" (sent twice)

Covered by `CLAUDE.md` (§3). Send it once; a repeat looks like a second request.

**7.2 Monetisation doc**
> how can i earn from this website and scale it for funding… Focus on features which user will actually pay for…
> marketplace for job seekers and recruiters/referral asking…

```text
Write docs/monetization-and-growth.md. Audience: me (founder) and future investors.
1. Who would pay, how much, and why (job seekers, referrers, recruiters, colleges), with evidence or "UNKNOWN".
2. 8–12 paid features ranked by willingness to pay × effort; include a referral marketplace.
3. Pricing for India (₹), free vs paid split.
4. Growth channels with the first 3 experiments to run, each with a success metric.
5. Roadmap Now / Next / Later.
No invented market sizes; cite or say UNKNOWN.
```

**7.3**
> add a link to careers page for each company in companies tab

Clear already. Optional: "…opens in a new tab."

**7.4 Announcements**
> I want to mail existing users everytime new and important feature is added…

```text
Build feature announcements:
- Each announcement lives in a config file: title, what it is, how to use it, why it helps, CTA link.
- Shown as a "What's new" card on the site, and sent once by email to every existing user when I press "Send"
  in /admin (never automatically).
- Users can unsubscribe from announcements but keep daily jobs.
First announcement: the careers-page links.
```

**7.5 Placement** ("keep announcements section on top of companies tab", "in admin tab also")

```text
Show the "What's new" section at the top of the Companies and Admin pages.
```

**7.6**
> The website is slow when 3/4 concurrent sessions are going on with different users

```text
[prod] Pages take <N> seconds to load when 3–4 people use the site at once (seen at <time IST>, pages: <…>).
Measure first (server CPU/RAM, slow requests), find the cause, fix it.
Done when: with 5 simulated users, every page loads in < 2 s.
```

*Why: give the numbers, the time and a target, so Claude can measure against them.*

**7.7 Interview prep**
> I want you to create a doc for my interview preparation… As a master candidate… problems I faced… experiments…
> technical/functional/behavioural questions… PM/product analyst interview… McKinsey or any framework… update
> everything in the docs… deploy to prod

```text
Write docs/interview-prep.md for PM / Product Analyst interviews about this project.
1. 2-minute and 30-second pitch.
2. Fact sheet: every number I can quote (users, companies, times, tests), each with its source.
3. 10–15 STAR stories (problem, what I did, result, lesson), from real events in git and the docs.
4. 40 likely questions (product sense, metrics, technical, behavioural, guesstimate) with structured answers
   (STAR / CIRCLES / issue tree).
5. Weak spots an interviewer will probe, with honest answers.
Only real facts; mark anything I should verify.
Separately: update the other docs and deploy to prod (two tasks, two commits).
```

**7.8 Progress check** ("continue, is it finished?", "push the doc changes to github until then")

Fine as is. Or: "Status? Push what's done so far."

### Phase 8. Reliability incidents (2–3 Dec)

**8.1**
> why is it taking so long to send email to new user

```text
[prod] A new user signed up at <time IST>; their first email hadn't arrived after <N> minutes.
Expected: within 15 minutes. Find where the time goes and propose fixes (no trade-off that loses jobs).
```

**8.2 The no-loss rule** ("did you trade off on searching the given site and lesser jobs?", "I don't want any
trade-off where I'm losing any given job")

This rule belonged in the first brief. It's now in `CLAUDE.md` (§3). Asking Claude straight out to list every
trade-off it made was a good move. Keep doing it after big changes.

**8.3 Missing email**
> I haven't received the 5PM email. / All was working fine before the updates done today. What changed? / why
> haven't i still received the mail for today?

```text
[prod] My 17:00 IST email didn't arrive today (checked inbox + spam at 17:40). It worked until yesterday;
today's deploys were at <times>. Find the cause from the logs, send today's email now, and fix it so it can't
recur. Tell me what changed today that broke it.
```

*Why: it covers all three messages, with times, and asks for a recovery, a root cause and a fix that prevents a
repeat.*

**8.4**
> For Siddhant, keep only Software Engineer as a role, delete all others

Clear. Add the environment: "[prod] For user Siddhant, …".

**8.5 Shared search**
> Does the search for one role… take place individually for everyone? Can we implement feature where the search
> only takes place for the earliest user for a role and then we keep the details… send that to different users?

```text
Question first: is a role searched again for every user who has it? If yes, design sharing: search each
role once per day and send the results to every user with that role. Show the expected time saved with today's
numbers, and any case where a user could miss a job. Don't build until I say.
```

### Phase 9. Monetisation build, UX, Ampere server (4 Dec)

**9.1** "What is there to be implemented for monetization and new features?" → "build 1 and 2"

```text
Build 1 (launch readiness: terms, 18+ consent, grievance contact, email confirmation) and 2 (waitlist buttons
for Pro and Request referral, with click counts in /admin). Dev first; add an announcement for 2.
```

*Why: naming the items guards against the list being renumbered between messages.*

**9.2 Sign-up and settings tweaks**
> Change to "Your Name" at sign-up as required / …have an option to disable the role card once selected / …convert
> "Job roles" field to auto-complete drop-down and fill in all possible job roles

```text
Sign-up and Settings fixes, all on dev:
1. Sign-up: the field label becomes "Your name", and it's required.
2. "What are you looking for?": a selected role card turns into a "selected" state and can't be picked twice;
   tapping it again removes it.
3. Settings > Job roles: autocomplete with ~200 common job titles (Indian market naming); free text still allowed.
```

*Why: three tweaks in one message, numbered, cost one round trip instead of three.*

**9.3 "Partial" searches**
> why the search is sometimes "partial". How can we fix that. Also, why chromium search is one at a time, cannot we
> multi-task? → do all 3

```text
Do (a) the Thoughtworks/Cursor fix on prod, (b) parallel tabs for the 4 browser-only sites (measure memory on
the server first and revert if it drops below 200 MB free), and (c) start the free Ampere retry.
```

**9.4 Standing rule + admin columns**
> everytime I add a new customer facing features, you should update what's new and announcements… keep the emails
> ready… in admin tab, under users-add two columns-> Email sending timing and search status

Two prompts in one. The first is a standing rule: put it in `CLAUDE.md` (Claude also saved it to memory). The second:

```text
/admin > Users: add two columns: "Email time" (IST) and "Search": running now / last run (time, status).
```

**9.5 Oracle console help** ("estimated cost is showing as this when i select ampere", "what to fill here", "where
to go", "it's done", "it printed 1", "it printed 2")

Screenshots and pasted output were the right input. Add one line of context with each: "Screenshot of the
Create Instance cost estimate: is this free?"

**9.6 UX polish**
> instead of static, keep what's new cards dynamic with horizontal sliding windows / when i click "search now and
> email" button, if the email is not confirmed, don't initiate search and ask user to confirm email / All the CTA
> for users should be a pop-up window, not a notification

```text
UI changes on dev:
1. What's new: a horizontal carousel (swipe on phone, arrows on desktop), newest first.
2. "Search now & email": if the email isn't confirmed, open a pop-up asking to confirm (with "Resend link")
   instead of searching.
3. Every call to action users must act on becomes a pop-up (modal) instead of a toast/banner. Keep toasts
   for plain status messages.
```

*Why: item 3 says where to stop. "All CTAs" could have taken in harmless status messages too.*

**9.7 Docs update**
> update the docs (all) and push changes to github. Use PM skill

```text
Use the PM roadmap skill. Update all docs to match the code as of today: product overview changelog,
README, interview fact sheet, and a Now/Next/Later roadmap in monetization-and-growth.md. Push to GitHub.
```

### Phase 10. Fundraising, launch, diligence (4 Dec)

**10.1 Fundraising**
> create a doc for potential early investors or startup funding drives. I have zero knowledge…

```text
I'm a first-time founder with zero fundraising knowledge. Create:
1. docs/fundraising-guide.md: realistic, India-specific steps from today (pre-revenue, ~6 users) to a
   pre-seed: grants (e.g. Startup India Seed Fund), incubators, angels, what each wants to see, timelines,
   what to prepare. Mark what is UNKNOWN for us.
2. docs/pitch-deck.md: 10–12 slides (problem, solution, demo, traction, market, model, competition,
   team, ask) using only our real numbers.
Use the pitch-deck / founder skill if available.
```

**10.2 Launch without being copied**
> I want to share this beta version on linkedin, but i fear someone will copy this idea… → create a separate doc

```text
Write docs/launch-playbook.md: what to do before posting the beta on LinkedIn so I can get users without
being cheaply copied, and gather traction an incubator wants. Cover: what to keep private (company list,
methods), what can and can't be protected in India (trademark, copyright, NDA), the post itself
(draft it), and which metrics to track for 4 weeks.
```

*Why: ask for the doc in the first message instead of a second one.*

**10.3 Diligence premortem**: already a strong prompt (role, tone, sections, "say UNKNOWN"). Two fixes: fill the
`[Who pays and why now?]` and `[What do they do today instead?]` placeholders yourself, or write "infer from docs
and mark as assumption"; and drop the `[0.6.x]` citation tags copied from the template, which point to nothing
here.

**10.4 Audit fixes** ("fix 1, 2, 3", "fix 4,5, update the docs and deploy to prod")

Good: short and precise. Add timing to the second: "…deploy to prod after tonight's 19:00 emails" (or "now,
and re-run my 17:00 email by hand"), since Claude flagged that a deploy would stop the running search.

### Phase 11. Search speed (5 Dec)

**11.1 Status checks** ("did my 17:00 email go out?", "run search now and email for me", "did the email go out?")

Clear as is. To get one answer instead of two: "[prod] Did my 17:00 email go out? If not, why, and send it now."

**11.2 Slow search**
> earliest versions of this website, the search was fast 5-10 mins. Now it's gone very slow. Can you compare why…
> Can we switch to earlier implementation for search

```text
[prod] Search took 5–10 min in early November; now it takes 1–2+ hours. Compare then vs now: number of companies,
roles, requests and refusals, and time per stage, from logs and git. Explain the cause in plain English.
Then options to make it fast again, each with time saved and jobs at risk. Reverting is fine only if no
jobs are lost.
```

*Why: it states the no-loss rule here. The old code was fast partly because it missed jobs.*

**11.3**
> Can we switch the email sending time to 1900 hrs for all and execute search 2 hrs earlier so that each user gets an
> email at 1900 hrs

Strong prompt: goal, mechanism and outcome. It led to the follow-up "does it assure exactly 1900?". Ask that
up front: "…and guarantee the email goes at 19:00 even if the search runs late."

**11.4**
> can we implement the search to once per company… scrapes for all roles, separates them as per user… Will it
> decrease search timing?

Strong prompt: it proposes a mechanism and asks for the effect. Add: "Estimate with real numbers before
building."

**11.5**
> Remove big tech companies like Accenture where multiple role for the same job is there and implement changes 1 & 2
> → (interrupted) → Go ahead with all 3

```text
1. Measure each Workday company's India job count (one request each, after today's searches finish).
2. Turn off companies with > 500 India jobs whose listings are mostly duplicate roles (Accenture, …);
   show me the list before turning them off.
3. Build the hybrid Workday read (whole list once if cheaper, else per role).
4. Add the 18:55 cut-off.
Dev first, tests, then tell me.
```

*Why: "companies like Accenture" needed a rule. Here the rule is a measured threshold, reviewed by you before
anything is turned off.*

**11.6**
> reframe the announcement mail for this w.r.t why 1900 hrs is the best time for them

```text
Rewrite the 7 PM announcement around the user's benefit: why 19:00 is the best time to get new jobs (all of
today's postings in one email, apply after work, be early in tomorrow's screening). Subject ≤ 60 chars.
Keep the "change your time in Settings" line. Show me the text before shipping.
```

**11.7**
> deploy to prod. Update the docs with search as a challenge and timeline and situation and change i did

```text
1. Deploy to prod after the 19:00 emails.
2. Docs: write the search-speed story as a case study in product-overview.md and as a STAR story in
   interview-prep.md: situation, timeline (dates), root cause, options considered, what I changed, results
   with numbers (before/after), trade-offs accepted.
```

**11.8**
> new announcement email text is same as the earlier one

```text
[prod] The 7 PM announcement email preview in /admin still shows the old text at <time>. Is the new text
deployed to prod? Don't let me send it until it is.
```

*Why: say where you looked (the prod admin preview). Claude can then tell "not deployed yet" from a real bug in one step.*

### Phase 12. This request (9 Dec)

> as a master prompt engineer/PM giving you instructions, how would you improve/change each and every prompt…
> Create a doc… add it in docs as md

```text
Act as a prompt engineer and PM. Read every prompt I've sent in this project (all sessions). Write
docs/prompt-playbook.md:
1. Patterns that cost the most time, with counts.
2. A reusable prompt template.
3. Standing rules to put in CLAUDE.md so I stop repeating them.
4. Every prompt, in order and grouped by phase: original -> better version -> one-line why.
Redact passwords, emails and IPs. Push to GitHub.
```

---

## 5. Three habits to keep

1. **Rules once, in `CLAUDE.md`.** No-loss search, deploy timing, docs and announcements: write each down once,
   never retype it.
2. **Every task gets a "done when".** One measurable check beats a paragraph of description.
3. **Problem reports carry facts.** Say the environment, user, time (IST), what you expected and what you saw.
