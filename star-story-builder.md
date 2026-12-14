# STAR Story Builder

A worksheet for engineers who do great work and undersell it in interviews.

Most candidates describe their team's work. Hiring managers hire *you*. This worksheet forces the distinction.

## The framework

- **S — Situation:** The context. What was broken, missing, or at stake? (2–3 sentences max)
- **T — Task:** What *you* were responsible for. Not the team. You.
- **A — Action:** What you specifically did. Decisions you made, tradeoffs you weighed, things you built.
- **R — Result:** Measurable outcome. Numbers, before and after. Then what you learned.

Aim for 2 minutes spoken. Situation and Task together should take under 30 seconds. Most of your time belongs in Action and Result.

## Worksheet (copy this for each story)

**Story title:** (e.g. "Cut checkout latency")

**Situation**
- What was the problem or opportunity?
- Who was affected, and how badly?
- What constraints existed? (deadline, headcount, legacy system, budget)

**Task**
- What was I personally accountable for?
- What would have happened if I had done nothing?

**Action**
- What did I decide, and what alternatives did I reject? Why?
- What did I build, change, or persuade others to do?
- Where did I disagree with someone, and how did we resolve it?
- What was the hardest technical call in this project?

**Result**
- What changed, in numbers? (latency, cost, revenue, error rate, time saved, adoption)
- How was it measured, and over what period?
- What would I do differently now?

**The follow-up questions they will ask** (prepare these now)
- "What was your specific contribution vs. the team's?"
- "Why that approach over the obvious alternative?"
- "What broke, and how did you find out?"
- "If you had another month, what would you improve?"

## Worked example (fictional)

*This example is invented to show the shape. Always tell your own real stories.*

**Situation:** Our checkout API had a p95 latency of 2.8 seconds, and mobile conversion dropped 9% during peak traffic. The team had two engineers and a hard deadline before Black Friday.

**Task:** I owned the latency workstream end to end, from profiling to rollout.

**Action:** I profiled the request path and found 60% of the time in three sequential database calls that could run in parallel, plus an N+1 query in the discount service. I parallelized the calls, added a request-scoped cache for discount rules, and rejected a full rewrite of the service because the deadline made it too risky. I rolled out behind a feature flag at 5%, then 25%, watching error rates at each step.

**Result:** p95 latency fell from 2.8s to 640ms. Mobile checkout conversion recovered the full 9% and gained another 2% during the Black Friday window. What I'd do differently: add latency budgets per endpoint from day one, so the regression would have been caught in CI instead of in production.

## Build your story bank

Prepare 5–7 stories covering these themes. One story can serve several themes.

1. A hard technical problem you solved
2. A disagreement you navigated
3. A failure or mistake and what changed after
4. Leading without authority (mentoring, driving a project, influencing a roadmap)
5. A tradeoff between speed and quality
6. Something you built from zero
7. Improving a system nobody owned

## Rules that keep you credible

- **Never invent numbers.** If you don't know the exact figure, say how you'd estimate it and what you observed. Interviewers respect "we didn't instrument that, here's what we saw instead" far more than a suspiciously round metric.
- **Say "I" for your work, "we" for the team's.** Hiding behind "we" is the fastest way to sound like a passenger.
- **Name the tradeoff.** Every real decision rejected something. If your story has no cost, it sounds made up.
- **End with the lesson.** Seniority shows in what you'd change, not in claiming it was perfect.

---

Preparing for a move? See open engineering roles at https://marazulholdings.com/talent/jobs or join the talent network at https://marazulholdings.com/talent/network. Questions: recruiting@marazulholdings.com
