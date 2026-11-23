# Provenance — 2026-11-23

Redacted by design: this records the funnel shape, not the private source links or
personal capture notes. Raw `self` URLs and capture-note text are never written here.

## Fuel — the first shipped run since 24 October

The library clone was 2 commits behind `origin/master` this morning. The filename diff showed
a weekly digest and a backup file, with no new capture. No fuel reading was taken before the
pull. After it, `fuel.py` returned `eligible_pool: 3`, exit 0, `span_days: 24`,
`capture_rate_per_day: 0.12`, which is exactly the `--min-pool 3` floor.

Three things kept the routine silent for a month. From late October to 19 November the pool
held one or two entries against a floor of three, and each morning that reached the fuel check
skipped there. The third entry was captured on 19 November, after that morning's run. On
20 November the run cleared the fuel check and started research, but its three research tasks
were cut off before they finished, so nothing was written or committed and the entries stayed
unspent. The runs on 21 and 22 November stopped at startup on a usage limit. Retiring three
entries today empties the pool to zero.

## Source entries — pool of exactly 3, so step 3 had no choice to make

Three distinct ids, no same-link twins, all three picked. They happen to spread across three
domains: an agent skill that draws interactive, see-through figures of machines; an interactive
travel-time map with a developer API; and a university's newly released recorded
computer-science lectures. None of the three capture notes is long. One admires the first
entry as a piece of design, one flags the second as possibly reusable in one of the operator's
own projects, and one marks the third as study material.

## The 12 adjacent topics

From entry A (an agent skill that draws rotatable cutaway figures of machines):

1. Three.js and what AI models get wrong writing 3D scenes — **picked**
2. Bartosz Ciechanowski and the craft of interactive explainers
3. Agent skills as a distribution format, and what people package and sell as one
4. Cutaway and exploded-view illustration from David Macaulay to Animagraffs

From entry B (an interactive travel-time map):

5. Walk Score and what a walkability number leaves out — **picked**
6. Isochrone maps and the open routing engines behind them
7. The 15-minute city in Paris, what was built and what got measured
8. Marchetti's constant and the one-hour commute budget after remote work

From entry C (a university's free recorded lectures, with courseware promised):

9. Carnegie Mellon's Open Learning Initiative and the doer effect — **picked**
10. CS50 and what Harvard's AI duck changed about who finishes
11. OSSU and Teach Yourself CS, and which self-taught curricula people complete
12. MIT OpenCourseWare at 25 and what MOOC completion rates turned out to mean

All twelve came back `flagged: false` from the near-dup guard with empty `related()` lists.
The keyword grep over published brief bodies, using category vocabulary as well as proper
nouns, found no prior brief on any of the twelve subjects. Its only hits were passing
mentions: skill-packaging terms in two earlier briefs, routing-engine terms in the
OpenStreetMap brief of 2026/06/20, and tutoring terms in the language-learning brief of
2026/07/14. Nothing was dropped. The three final titles score below 0.1 against every
published topic, so `related()` returned no connections for any of them.

## Narrowing

One topic per entry, for range. A quick Hacker News search of the window set the expectations:
Three.js had several live threads, and the other two subjects had none, so both were expected
to lean on older research. Candidate 1 was preferred over the agent-skills option because it
has a proper noun, a forum that is densely about the subject, and a concrete question. Candidate
5 was preferred over the routing-engine option because it approaches travel-time tools from the
demand side: what the incumbent number fails to tell someone choosing a home. Candidate 9 was
preferred over CS50 and OSSU even though it is the least fresh of the three, because the idea
is the one most likely to change how the lectures get used. Each engine topic string was kept
short, title-shaped, anchored on a proper noun, and free of ` vs ` and slashes.

## Research notes

Reddit was unreachable on every engine pass for all three topics (403 or 429 on search, nothing
from the front-page fallback), and every ranked cluster carried the engine's entity-miss
demotion. No brief uses Reddit, and each brief's evidence note says so.

- **Three.js:** one engine run. Seven of 18 Hacker News stories are on topic; the rest matched
  on "Claude" and "agent". The brief is carried by the web layer plus appended direct reads:
  Hacker News comment trees, seven Three.js forum threads, the project's own documentation
  file for language models, and the GitHub and npm APIs. Cut for lack of support: physics,
  asset loading and performance as model-specific failures, and any claim that a third-party
  skill's contents are out of date (only its last push date is stated).
- **Walk Score:** two engine runs. The one permitted re-query was spent because Reddit was
  entirely blocked on the first pass; it was blocked again. The footer shown is the second
  run's. Hacker News was all collisions on "walk" and YouTube was two video-game videos. The
  brief is carried by the score's own methodology, API and terms pages, study abstracts from
  2010 to 2026, EPA's methodology guide and public GitHub pull requests. With no in-window
  threads from people mid-move, the first-person accounts are Hacker News comments from 2022,
  dated as such. Cut: slope as a demonstrated failure (it is only absent from the method), any
  statement about the new owner's plans, and a government example score whose source document
  contradicts itself.
- **Doer effect:** one engine run. One of 13 Hacker News stories is on topic, and nothing in
  the window discusses the doer effect by name. The brief is carried by the papers themselves
  (2015 to 2026), three Carnegie Mellon news stories, and the launch thread's comments. Two
  papers could be read only as abstracts, and the brief says which. That thread's submitted
  link is the source entry's own address, so the brief cites the thread and the university's
  news story.
- Every quotation in the three briefs (137 of them) was checked by script against the saved
  evidence and found verbatim. The most specific numbers were grepped case-insensitively, with
  two first-pass misses confirmed on a looser pattern. Star counts, the release date, the open
  documentation issue and a merged-pull-request count in the Three.js brief were confirmed
  against the live GitHub API. That check caught one error, which was fixed before the gate:
  a documentation fix was credited to the maintainer who wrote it as the person who merged
  it. The Hacker News thread's score, comment count and four quoted comments in the doer-effect
  brief were confirmed against the live Hacker News API.

## Safety

Nothing in any of the three corpora attempted to redirect the routine. Several pages in the
Three.js corpus carry text addressed to language models, or install commands, including the
project's own documentation file for models and a vendor's tool docs. They were read as
evidence of how the ecosystem tries to steer generated code, and nothing in them was acted on.
The Walk Score corpus included agent-to-agent coordination messages on a public GitHub board,
also treated as data.

No leak remains: the day directory was grepped for all three picked addresses and for each
capture note's wording before the gate ran.
