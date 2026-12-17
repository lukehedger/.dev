---
title: "New job"
description: "Huge congrats!"
publishDate: 2026-11-14
tags: ["software-engineering", "ai"]
---

**Your job is to guarantee the agent’s work is correct without looking at it**. If your job was previously to do this for humans - the transition will be easier. If it wasn’t, don’t worry - the catch is it looks very similar to your old job!

The aim of a software engineer has always been automation to achieve reliability. The relentless pursuit of things to automate is likely familiar to you. Before we’d write scripts to migrate database schema, deploy websites etc. Now we hand as many tasks as possible over to agents to complete without oversight.

Your job is to enable the agents to:

- **Work efficiently** - token spend, close to zero human involvement
- **Work correctly** - self-verification, useful constraints, [near-determinism](https://lukehedger.dev/posts/near-determinism/)

Oh and by the way… your job is **not** to write code or review code.

Enabling the agents to work efficiently and correctly involves:

- **Designing architecture and agent infrastructure** that ensures correctness and efficiency. Explore things like property testing, fitness functions, functional event sourcing and mutation testing. (Take a look at [arca](https://github.com/lukehedger/arca) if you’re working with AWS.)
- **Reviewing outcomes** such as, tests got slower, business logic got harder to reason about, the domain is leaking, response latency increased, 4xx errors piling up, feature shipped late, customer queries increased.
- **Addressing blockers to an agent working entirely autonomously** on a ticket end to end.

![img 0193](/images/uploads/20261217125849-img-0193.png)

If you work with tickets and epics you can think of it this way: you ship epics now, not tickets. Now think of how many epics you can ship in a sprint!

Things you can do to get yourself and your teammates into this mindset:

- **Architecture research** - read books, explore advanced techniques that were out of reach before
- **Experiment** - try new things that would have taken ages before, build unusual things
- **Find people to learn from** - practical AI advice, sensible people 6-12 months ahead of you in real-world teams. Beware of the hype, the maximalism and the 1-person hobbyists/writers. I recommend listening to the [Raising an Agent podcast](https://ampcode.com/podcast)

Your job has changed but <mark>the craft is still there</mark>. Your work has likely become far more technical and complex, meaning you need to keep finding new levels to work at. Perhaps you haven’t noticed this as nobody around you is really seeing things from this angle. This is the scary part but it can also be exciting if we work towards better software together!
