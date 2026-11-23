---
ready: true
---
🎲 *Random Learning — 2026-11-23*

Three proxies standing in for the real thing: code that runs for a picture that looks right, distance to shops for walking, and watching for learning.

*1. What AI models get wrong when they write Three.js*
The top complaint is version drift. Models write the Three.js of their training years, and the project's own file for language models opens with a "WRONG - outdated pattern" example: a script tag loading r128, from April 2021.

• *The quick tell is the imports.* `three/examples/js/...` or globals like `THREE.GLTFLoader` mean pre-module output.

• *The target keeps moving.* r187 shipped on 30 October with 79% of core changes on the WebGPU and TSL side. One forum poster on models: "They’re 20 versions late for 3D on the web."

• *Even the fixes drift.* On 20 November the project patched its own LLM docs because the WebGPU example "fails to resolve in a browser".

• *The other failure is visual.* "A coding agent that writes three.js code cannot see what it drew." This month's tools all add eyes: multi-view screenshots, a clock the agent can step, vision-reviewed build passes.

• *Hand-built work shows up as measurements.* One pixel covers about 4 mm of a kitchen model, so joints drawn 2.4 mm wide became "a row of dots that shimmers".

*2. Walk Score, and what a walkability number leaves out*
It is distance to amenities, adjusted for density and street layout. Sidewalks, crossings, traffic, crime and slope are not in it.

• *It does predict errands.* People who moved across more than 48 points changed by about 1,100 steps a day.

• *It misses most walking.* A Yale-led test of a Walk Score-style index against GPS traces from about 18 million devices found R² of 0.51 for destination walks and 0.03 for recreational ones, which were 69% of trips.

• *It overrates strip malls and is not a safety rating.* Higher-scoring school zones in three Canadian cities had more child pedestrian injuries.

• *Score the address, not the neighbourhood:* 73 against 35 in one part of Austin.

• *For builders the licence is the wall.* No caching without consent, and the free plan is 5,000 calls a day for free consumer apps. The rankings page is still headed 2021.

*3. Carnegie Mellon's doer effect, and what a lecture is worth*
The famous claim is that doing teaches "six times" more than watching. It is a ratio of coefficients from one 2013 MOOC, on quizzes drawn from the practice tool's own item bank.

• *On the lecturer's final the gap closed.* Heavy doers were excellent 16% of the time, heavy watchers 15%, and students who did both 31%.

• *The multiple moves with the method:* six, 3.6, 2.4 and 1.5, all from the same course.

• *Randomised, the lecture didn't lose on scores* (d = .29 and .12, neither significant). It lost on time: the problems took 6.7 minutes against 15.1 for the video.

• *Learners can't tell.* Practice raised scores by 19 points and their own sense of learning not at all.

• *This month CMU put its lectures on YouTube,* and the 334-comment Hacker News thread asked for the exercises.

_Sources: last30days across HN, X, GitHub, YouTube + web. Reddit was unreachable for all three._
