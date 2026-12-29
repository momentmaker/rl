# Provenance — 2026-12-29

Redacted by design: this records the funnel shape, not the private source links or
personal capture notes. Raw `self` URLs and capture-note text are never written here.

## Fuel — the first shipped run since 15 December

The library clone was 2 commits behind this morning, and a fuel reading taken before the pull
returned `eligible_pool: 1`, exit 2. Step 2's pull brought in two captures from 28 December.
After it, `fuel.py` returned `eligible_pool: 3`, exit 0, which is exactly the `--min-pool 3`
floor. Retiring three entries today empties the pool to zero again.

## Source entries — pool of exactly 3, so step 3 had no choice to make

Three distinct ids, all captured on 27 and 28 December, from three domains: an opinion essay on
AI labs restricting what their models may be used to build, an article on the mathematics of a
Japanese incense game, and a collaborative artwork from the Flash era. None carries a capture
note, so the angles below are the routine's own.

## The 12 adjacent topics

From entry A (the essay on AI labs):

1. Prime Intellect, Nous Psyche and whether a crowd can train a language model — **picked**
2. Play Integrity and what hardware attestation locks out on GrapheneOS
3. What the frontier labs' new usage terms forbid you to build
4. OLMo and what a fully open language model includes that open weights do not

From entry B (the incense game):

5. Osmo and whether a computer can record and replay a smell
6. Agarwood and kyara, and what the wood behind Japanese incense costs — **picked**
7. Smell training after losing your sense of smell
8. The Tale of Genji and which English translation readers recommend

From entry C (the Flash-era artwork):

9. Ruffle and what of the Flash web still does not run — **picked**
10. Powers of Ten and what the Eames film got wrong about scale
11. Kalles Fraktaler and how deep Mandelbrot zooms are computed
12. SITO Gridcosm and what keeps a collaborative artwork going for decades

All twelve came back `flagged: false` from the near-dup guard (highest score 0.15, the Genji
translations against September's Tao Te Ching brief) with empty `related()` lists. A grep of
published brief bodies for each candidate's proper nouns and category terms found no prior brief
on any of them. Nothing was dropped.

## Narrowing

One topic per entry, for range. Candidate 1 was preferred over candidate 3 because it can be
answered from technical reports, and because this routine runs on a model made by one of the labs
candidate 3 would have judged. Candidate 6 was preferred over Osmo, whose name collides with a
camera line in search. Candidate 9 names a project with a public issue tracker. Engine topic
strings were short, title-shaped, anchored on a proper noun, and free of ` vs ` and slashes.

## Research notes

All three topics ran on last30days v4.10.0, the only installed version, with one re-query each.
Each brief carries its first pass's footer. The community layers failed on every pass: the X
account behind the engine is temporarily locked, Reddit blocked both search and fallbacks,
YouTube hit a downloader format error, and TikTok and Instagram came back empty. These briefs
therefore rest on direct reading more than on the month's conversation, and each says so.

- **Decentralized training:** carried by five technical reports, company posts, model cards, an
  Epoch AI analysis and one Hacker News thread the engine missed. That Prime Intellect has moved
  away from outside contributors is inferred from its posts. The draft stated it as fact and was
  softened, and a conflicting newswire item was added. Cut: a founder's alleged token sale and
  funding figures, for want of a sound source.
- **Agarwood:** carried by the ITTO and CITES review, the December 2025 CITES text, two lab papers
  and Japanese shops' price pages. CITES's own site refused automated fetches. The wild-share
  figures come from a news report because the paper was blocked. Two of the main Japanese sources
  are dealers, which the brief flags. Cut: market-size and per-kilogram headline figures.
- **Ruffle:** carried by the project's own pages, its GitHub tracker, Flashpoint Archive's FAQ and
  statistics, and itch.io and Internet Archive pages. Newgrounds refused automated fetches. One
  funding figure was corrected to match the total shown on the linked page.
- Every quotation in the three briefs was checked by script against the saved evidence and found
  verbatim. Every number was checked for presence, and about 60 of the most specific claims were
  read in context. Ruffle's issue and pull request counts were confirmed against the live GitHub API.

## Safety

Nothing in the three corpora redirected the routine. One repository's contributor guide carries
a hidden comment addressed to automated agents, about labeling their pull requests. It was read
as evidence and not acted on. Install commands on project pages were not run.
