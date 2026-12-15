# Part 2: STAR Story Bank and System Design Worked Examples

Part 1 gave you the STAR worksheet and the system design checklist. This part turns both into systems you can actually run in an interview loop: a story bank that covers every behavioral question with seven stories, and two full system designs walked end to end with real numbers, including an AI system design.

All examples in this file are fictional. They show the shape. Always tell your own real stories and design with your own reasoning.

## The story bank matrix

Most engineers prepare stories one question at a time and run out by the third interviewer. Prepare seven stories instead, and map each one to every question type it can answer. One strong story usually covers three or four.

| Story | Conflict | Failure | Leadership | Ambiguity | Technical depth | Speed vs quality | Mentoring |
|---|---|---|---|---|---|---|---|
| 1. Hard technical problem | | | | x | x | x | |
| 2. Disagreement navigated | x | | x | | | | x |
| 3. Failure and what changed | | x | | x | x | | |
| 4. Led without authority | x | | x | x | | | x |
| 5. Built from zero | | | x | x | x | x | |
| 6. Improved an unowned system | | x | x | | x | | |
| 7. Tradeoff under deadline | x | | | | x | x | |

How to use it:

1. List your seven stories in the left column, one line each.
2. Mark every question type each story can honestly answer. If a column is empty, that is your prep gap. Find or reframe a story before the loop, not during it.
3. If one story is marked in five or more columns, it is probably too vague. Split it or sharpen the details.
4. In the loop, track which stories you have used with whom. Interviewers compare notes. Repeating the same story to three people reads as a thin track record, even when the story is great.

## Three lengths for every story

Different interviewers want different lengths. Prepare each story at three sizes so you never ramble or undersell.

**30 seconds, for recruiters and screens.** Problem, your role, headline result. One or two sentences each.

**60 seconds, for hiring managers.** Add the key decision and the tradeoff you rejected.

**120 seconds, for panels and deep dives.** Full STAR, including what broke, how you found out, and what you would change.

Fictional example, same story at three lengths:

- **30 seconds:** "Our checkout API had a p95 latency of 2.8 seconds and mobile conversion was dropping 9 percent at peak. I owned the latency work end to end. We got p95 to 640 milliseconds before Black Friday and conversion recovered fully."
- **60 seconds:** Add: "Profiling showed 60 percent of the time in three sequential database calls plus an N+1 query. I parallelized the calls and added a request scoped cache, and I rejected a full service rewrite because the deadline made it too risky."
- **120 seconds:** Add the rollout and the lesson: "We shipped behind a feature flag at 5 percent, then 25 percent, watching error rates at each step. What I would do differently is add per endpoint latency budgets in CI, so the regression gets caught before production instead of during peak."

Practice rule: if your 30 second version needs the 120 second version to make sense, your headline result is not clear yet.

## Evidence prompts

Strong stories point to proof. For each story, write down what evidence exists, even if you never show it. Knowing it exists changes how confidently you tell the story.

- What metric moved, from what to what, measured how, over what period?
- Is there a design doc, RFC, or architecture review you wrote or co-wrote?
- Is there a postmortem, and what action items came out of it?
- Launch notes, release notes, or a changelog entry with your name on it?
- A dashboard, alert, or runbook that exists because of your work?
- Customer quotes, support ticket volume change, or adoption numbers?
- Code review threads where your judgment changed the outcome?

If you do not know the exact figure, say how you would estimate it and what you observed. Interviewers respect that far more than a suspiciously round number.

## Scope signals

Hiring managers are quietly calibrating your level. Scope signals do that calibration for you, without you claiming a title.

For each story, note:

- **Team scope:** how many engineers, how many teams touched, did you coordinate across orgs?
- **User scope:** how many users, customers, or requests per day did the system serve?
- **Money scope:** revenue at risk, cost saved, budget you influenced, contract size unblocked.
- **Time scope:** deadline pressure, how long the work ran, how long the result has held.
- **Blast radius:** what breaks if this fails, and who gets paged.

Weak: "I improved performance on our API."
Strong: "I led latency work on a checkout API serving 40 million requests a day, with two engineers and a hard Black Friday deadline. p95 went from 2.8 seconds to 640 milliseconds."

Same work. The second version tells a hiring manager your level in one breath.

## Red flag phrases and replacements

These phrases make strong engineers sound junior. Catch them in practice, not in the loop.

| Red flag | Why it hurts | Say instead |
|---|---|---|
| "We just used Kafka." | Names a tool, not a decision. | "We needed durable, ordered, replayable events because billing could not lose a message, so we chose Kafka over a simple queue." |
| "It was a team effort." | Hides your contribution. | "The team shipped it. My piece was the migration plan and the rollout, and here is how I sequenced it." |
| "My manager told me to." | Sounds like an order taker. | "I proposed two options, recommended the second, and my manager approved it. Here is why." |
| "It worked fine." | No evidence, no measurement. | "Error rate held under 0.1 percent for 90 days, and support tickets on that flow dropped by a third." |
| "I am a perfectionist." | Cliche, no signal. | "I tend to over invest in edge cases, so I timebox design reviews and ship behind flags." |
| "That was not my job." | Reads as low ownership. | "Nobody owned it, so I picked it up, fixed the alerting, and handed it to the platform team with a runbook." |
| "We had no choice." | Hides tradeoff thinking. | "We had two real options. We picked speed, accepted the tech debt, and paid it down the next quarter." |

## System design worked example: rate limiter

Fictional design, real numbers. Prompt: design a rate limiter for a public API.

### Requirements

- Limit each API key to 1,000 requests per minute, with a burst allowance.
- Decision must add under 5 milliseconds of latency. It sits in the request path.
- Limits must hold across many API servers. A per server counter is not enough.
- When the limiter itself is down, fail open or fail closed? Ask. For a public API protecting backend capacity, most teams fail open with alerting, because blocking all customers is worse than brief overload. Say your choice out loud and why.

### Scale estimate

- 50,000 active API keys, average 200 requests per minute each, peak 3x average.
- Average load: 50,000 x 200 / 60 = about 167,000 requests per second. Peak about 500,000 requests per second.
- Storage per key: counter plus window timestamp, about 100 bytes with overhead. 50,000 keys is about 5 MB. Tiny. This problem is about latency and atomicity, not storage.

### Design

1. API gateway checks the limiter before routing to the backend.
2. Limiter state lives in Redis, one key per API key, using a token bucket: tokens refill at 1,000 per 60 seconds, bucket holds up to 1,200 to allow bursts.
3. The check and decrement must be atomic. Use a Redis Lua script so two gateway instances cannot both spend the last token. This is the sentence interviewers are listening for.
4. Return standard headers: limit, remaining, reset time. Clients that can see the limit behave better than clients that get surprise 429s.
5. On limit exceeded, return HTTP 429 with a Retry-After header.

### Tradeoffs

| Choice | What it buys | What it costs | When to reverse |
|---|---|---|---|
| Token bucket over fixed window | Smooth bursts, no boundary spike where a client sends 2x at window edges | Slightly more state and math per key | If clients need simple, predictable reset times more than smoothness |
| Redis over in memory per server | One global limit across all gateways | A network hop and a shared dependency in the request path | If approximate limits are fine, local counters with periodic sync are faster and simpler |
| Fail open on limiter outage | Customers keep working during a Redis incident | Backend can be overloaded exactly when you are already having an incident | If the backend is fragile or abuse is the bigger risk, fail closed for anonymous traffic, open for paid keys |
| Lua script over separate read and write | Atomic check and decrement, no race | Script logic lives in Redis, harder to test | If you move to a store with native atomic counters that fit the algorithm |

### Failure modes at 10x

- **Hot key:** one huge customer at 100,000 requests per second hammers a single Redis shard. Fix: shard that customer across multiple buckets and sum, or give top customers dedicated limiter instances.
- **Redis failover:** brief window where counters reset or double count. Decide in advance whether a short limit reset is acceptable. Usually yes, alert on it.
- **Clock skew:** token refill depends on timestamps. Use the Redis server clock in the Lua script, not gateway clocks.
- **Retry storms:** clients retrying 429s instantly multiply load. Retry-After plus jitter guidance in your docs, and count retries against the limit.

### Monitoring

- Limiter decision latency, p50 and p99. Budget is 5 milliseconds.
- 429 rate per customer tier. A spike means abuse, a bug, or a limit set too low.
- Redis memory, evictions, and failover events.
- Fail open activations. Every one should page or at least ticket, because you are running unprotected.

## AI system design worked example: RAG search

Fictional design. Prompt: design a search assistant that answers questions over a company's internal docs, with citations.

This is the design question founding and AI engineers are actually getting now. It tests retrieval quality and evaluation, not just boxes and arrows.

### Requirements

- Answer natural language questions over about 200,000 internal documents, updated daily.
- Every answer cites its sources. No citation, no answer.
- p95 latency under 3 seconds. Cost per query matters at scale.
- Respect document permissions. A user must never see content from a doc they cannot open.

### Ingestion pipeline

1. **Chunking:** split documents into chunks of roughly 500 to 800 tokens with about 10 percent overlap, keeping headings with their text so a chunk carries its context. Too small and chunks lose meaning. Too big and retrieval gets noisy and prompts get expensive.
2. **Embeddings:** embed each chunk with one embedding model, versioned. Store the model version with every vector. When you upgrade models, you re-embed everything, and mixing versions in one index quietly destroys quality.
3. **Vector store:** 200,000 docs at an average of 10 chunks each is 2 million vectors. At 1,536 dimensions and 4 bytes per dimension, raw vectors are about 12 GB, plus index overhead. That fits comfortably in a managed vector database or Postgres with pgvector. You do not need exotic infrastructure at this scale, and saying so is a senior signal.
4. **Metadata:** every chunk carries document ID, title, URL, updated date, and permission groups. Permissions are filtered at query time, before results reach the model.

### Query path

1. Embed the question with the same model version as the index.
2. Retrieve top 50 chunks by vector similarity, filtered by the user's permission groups.
3. Rerank with a cross encoder or a smaller model down to the top 5 to 8 chunks. Retrieval finds candidates, reranking finds relevance. Skipping rerank is the most common quality mistake.
4. Build the prompt: instructions to answer only from the provided sources, cite each claim, and say "I do not know" when sources do not cover the question.
5. Generate the answer, stream it, and render citations as links to the source docs.

### Latency and cost budget

- Embedding the query: about 50 milliseconds.
- Vector search plus permission filter: about 100 milliseconds.
- Rerank 50 chunks: about 200 to 400 milliseconds.
- Generation: 1 to 2 seconds, streamed so first token lands fast.
- Cost drivers are generation tokens and reranking. Caching answers for repeated questions and trimming chunk count are your two biggest levers. Name the tradeoff: more chunks in the prompt usually means better grounding and higher cost and latency.

### Evaluation, the part most candidates skip

- Build a golden set of 100 to 300 real questions with known good source documents, written with the teams who own the docs.
- Measure retrieval separately from generation: recall at 10 for "did the right chunk show up," then answer quality for "did the model use it correctly."
- Track citation accuracy: does the cited chunk actually support the claim?
- Run evals on every change to chunking, embedding model, reranker, or prompt. Without this, every improvement is a guess.
- Log unanswered and low confidence questions. That log is your roadmap for missing docs.

### Failure modes

- **Stale index:** docs updated, index not. Fix with incremental ingestion on document change events, plus a nightly reconciliation job that compares doc timestamps to indexed timestamps.
- **Hallucination despite retrieval:** the model answers from memory instead of sources. Fix with strict grounding instructions, citation requirements, and an eval that specifically tests questions the docs cannot answer. The correct behavior there is "I do not know," and you should test for it.
- **Permission leak:** retrieval returns a chunk the user cannot access. This is a security incident, not a quality bug. Filter by permission groups inside the search query, never after generation, and test with a restricted user account in evals.
- **Chunk boundary misses:** the answer spans two chunks and neither retrieves well. Overlap helps, and parent document retrieval, where you fetch the full section around a matched chunk, helps more.
- **Embedding model upgrade:** new model, old index, silent quality drop. Version every vector, dual index during migration, cut over only after evals pass.

### Tradeoffs to name out loud

| Choice | What it buys | What it costs | When to reverse |
|---|---|---|---|
| pgvector over a dedicated vector database | One less system, joins with metadata and permissions are easy | Less headroom at very large scale | Past tens of millions of vectors or strict latency needs, move to a dedicated store |
| Reranking top 50 to top 8 | Big relevance gain, smaller prompt | 200 to 400 milliseconds and per query cost | If latency budget is under 1 second, rerank fewer or skip and accept quality loss |
| Strict grounding with citations | Trust, auditability, fewer hallucinations | More "I do not know" answers | For brainstorming tools, loosen it. For internal knowledge, never |
| Smaller, cheaper generation model | Lower cost and latency at scale | Weaker reasoning on complex questions | Route by difficulty: small model by default, large model when retrieval confidence is low |

## How to practice this week

1. Fill in the story bank matrix with your seven stories. Find the empty column.
2. Record your 30, 60, and 120 second version of one story. Listen for red flag phrases.
3. Walk the rate limiter out loud in 45 minutes, then redo it at 10x scale.
4. Walk the RAG design out loud and spend five full minutes on evaluation. That is where you separate from other candidates.

---

Open engineering roles: https://marazulholdings.com/talent/jobs · Talent network: https://marazulholdings.com/talent/network · recruiting@marazulholdings.com
