# System Design Prep Checklist

What interviewers actually score in a 45-minute design interview, and how to structure your answer so they can score you well.

## The structure that works

1. **Clarify requirements (5 min).** Functional: what must it do? Non-functional: scale, latency, consistency, availability. Ask about read/write ratio, data size, and who the users are. Candidates who skip this design the wrong system beautifully.
2. **Estimate scale (3 min).** Back-of-envelope: requests per second, storage per year, bandwidth. Round numbers are fine. Show your reasoning out loud.
3. **Define the API (3 min).** The core endpoints or interface. This anchors the design in something concrete.
4. **Data model (5 min).** Entities, relationships, and why you chose SQL vs. NoSQL for each. "It depends" is only acceptable if you then say what it depends on and pick.
5. **High-level architecture (10 min).** Draw the boxes: clients, load balancer, services, cache, database, queues, workers. Walk one request through the system end to end.
6. **Deep dive (15 min).** The interviewer will pick a bottleneck. This is where seniority shows: partitioning, replication, caching strategy, consistency tradeoffs, failure modes.
7. **Wrap up (4 min).** Name what breaks first at 10x scale, what you'd monitor, and what you deliberately left out.

## What gets scored

- **Requirements gathering.** Did you ask, or assume?
- **Tradeoff reasoning.** Every choice has a cost. Name it before they ask.
- **Bottleneck awareness.** Where does this design hurt first?
- **Failure thinking.** What happens when this component dies at 2 a.m.?
- **Communication.** Can a smart non-expert follow your reasoning? This is a proxy for how you'll work with product, design, and leadership.

## Mistakes that sink strong engineers

- Jumping to microservices before the problem needs them. Start simple, earn complexity.
- Naming technologies instead of solving problems. "Use Kafka" is not an answer. "We need durable, ordered, replayable events because..." is.
- Designing for Google scale when the prompt says 10,000 users.
- Silence. Thinking quietly for three minutes reads as stuck. Narrate.
- Never mentioning monitoring, deployment, or data migration. Real systems have to be operated.

## Two-week prep plan

- **Days 1–3:** Refresh fundamentals: load balancing, caching, CDNs, database indexing, replication, sharding, queues, CAP theorem in plain language.
- **Days 4–10:** One design per day, out loud, timed at 45 minutes. URL shortener, rate limiter, news feed, chat system, file storage, notification service, search autocomplete.
- **Days 11–14:** Redo your two weakest designs. Practice the deep-dive questions: "How do you handle a hot partition?" "What if this cache is cold?" "How do you migrate this schema with zero downtime?"

## Questions to ask them

- "What scale is this system actually at today, and where does it hurt?"
- "What's the team's on-call load like?"
- "Build vs. buy: where does the team draw that line?"

Good questions signal you'll be a strong teammate, not just a strong candidate.

---

Open engineering roles: https://marazulholdings.com/talent/jobs · Talent network: https://marazulholdings.com/talent/network · recruiting@marazulholdings.com
