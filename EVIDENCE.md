# What was found: Agents explore worlds

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
The faults are well documented, and labs hire for evaluation in general, but I found no lab asking for an outside exploration service. PlayWorld (https://arxiv.org/abs/2608.13552) says people normally judge these models by playing them. XPENG's posting for a world-model engineer (https://freehire.me/jobs/senior-machine-learning-engineer-predictive-world-model-xpeng-motors-nfrtuu5x) includes building evaluation for long-run consistency, and MBZUAI advertised a world-model evaluation and safety role on 7 December 2026 (https://jobs.chronicle.com/job/38074222/research-scientist-world-model-evaluations-and-safety-/). Both point to doing it in-house.

## Who might pay
My inference: the small number of labs releasing interactive world models, and later game or robot teams that build on them. No paying customer was found.

## What the second check changed
The status and the promise of 2 hold. PlayWorld and WorldProbe do what was described, with one limit: PlayWorld's agents follow 171 set goals and start from a suggested action sequence, and WorldProbe's agent is also given goals, so neither is free wandering. BasinLens deserves more weight than it got, because it searches for valid starting points and action sequences that break a world model and confirms that the failure happens again, which is close to the 'return a replay' part. The first answer missed Reka, a company with a live public scoring site for world models. Reka's test uses fixed multiple-choice action sequences and no exploration, so it does not change the status. It does show that model makers can already get some outside testing without a contract. I found no lab asking for a paid exploration service.

## Closest matches
- [Reka WorldModelGym](https://reka.ai/news/worldmodelgym) (company, loose): A public test where a world model picks the best of five action sequences whose real outcomes are already known; model makers can submit their own model on the site, but nothing explores the world and long live use is not tested.
- [WMEval](https://arxiv.org/abs/2610.33894) (paper, near): Runs the same action sequences in a Unity game-engine scene and in an interactive world model across 9 scenes, using the engine as the right answer; the abstract says code is available.
- [WorldOlympiad 2.0](https://arxiv.org/abs/2611.41757) (paper, near): An AI agent system creates new physics-checked robot tasks, runs world models on them and scores the results, and turns its own diagnosed failures into updates to its tools.
- [BasinLens (Where World Models Break)](https://arxiv.org/abs/2608.22421) (paper, near): Searches for valid starting conditions and action sequences that make a world model fail badly, then repeats them with fresh random seeds and small edits to confirm the failure.
- [PlayWorld](https://arxiv.org/abs/2608.13552) (paper, same): AI agents play inside nine interactive world models across 171 set goals, such as turning a full circle to see whether the scene stays the same, and the results are scored for consistency, interaction and what happens out of sight. The abstract says code and data are available.
- [WorldProbe](https://arxiv.org/abs/2610.39721) (paper, same): An AI agent steers the camera live through 10 world models for up to 180 seconds per run and shows that memory of the scene over long stretches is weak even when picture quality holds up.
- [BasinLens (Where World Models Break)](https://arxiv.org/abs/2608.22421) (paper, near): Searches for valid starting conditions and action sequences that make a world model fail badly, then checks that each failure happens again with fresh random seeds and small changes.
- [Efficient Multimodal Agents for Auditing 3D Worlds (uses WorldAuditBench)](https://arxiv.org/abs/2611.25543) (paper, near): A group of small AI explorers wanders 3D worlds, triggers glitches and passes recordings to a stronger model for review; it solves 55.9% of 213 tasks. The worlds are built in ordinary game engines, not generated live by a world model.
- [ManaMind](https://manamind.ai) (company, near): Sells bots that play a game build through the screen without scripts and return verified bug reports with the frame and the steps; the page is about games and I saw no mention of generated worlds.
- [modl.ai](https://modl.ai/) (company, near): Sells AI agents that play uploaded game builds, including open-ended exploration, and report visual glitches and logic bugs with video, either on demand or automatically with each build.

## Turned out not to match
- PlayWorld: a real match for agents acting inside world models, but only with set goals and a suggested starting action sequence, so it does not cover unscripted wandering.

## World model companies whose pages mention it
- [Astrocade](https://www.astrocade.com/blog/world-models-need-causality) (announced only): It names automatic testing as the first use of this data, with agents that explore a newly made game, probe its limits and spot broken rules before players see it; it is written as something it can do, with no results, and the games are coded, not generated live.
- [MirroS (无限镜元)](https://mirros.ai/blog/harnesseval) (does it in house, partly): Partial match: HarnessEval-W uses software agents to look for evidence that a generated world broke physics, ignored the action or forgot a place, and gives a traceable record for each score across 18 models and 330 cases; the agents judge set test clips, they do not wander freely.

## LLM companies it came from
e2e, TesterArmy, ManaMind, Grego AI, Aucert, Composal, Simulithic, Structured AI
