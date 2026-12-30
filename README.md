## I find out how robot software fails

[![Paths of 16 simulated drones after losing GPS. Twelve end up more than 15 meters away.](https://ebeirne.github.io/og.png)](https://ebeirne.github.io)

| | What I tested | What happened |
|---|---|---|
| [px4-fault-tests](https://github.com/ebeirne/px4-fault-tests) | Broke one part at a time on a simulated drone: 240 flights with a fault, 60 without | 5 of 8 requirements passed. Losing GPS caused nearly every drone failure |
| [drone-nav-filter](https://github.com/ebeirne/drone-nav-filter) | Ran a C++ navigation filter 27,000 times, mostly on bad position data | Wrong without warning in 4% of runs, against 46% for a basic filter. It still misses slow drift |
| [handoff](https://github.com/ebeirne/handoff) | Checked 6,640 public robot recordings before anyone trains on them | About 1% flagged, not counting two datasets that repeat commands by design |

Outside my own projects: [a small fix merged into rdq](https://github.com/s1g6r/rdq/pull/2), and [a fault I reported in a public robot dataset](https://github.com/huggingface/lerobot/issues/5184).

Claude Code, an AI coding agent, writes the code. I choose what to test and approve each step.

I'm open to sales, support and testing jobs, in New York or remote: [ebeirne.github.io](https://ebeirne.github.io) or [LinkedIn](https://www.linkedin.com/in/ethanbeirne).
