# Provenance — 2026-12-31

Redacted by design: this records the funnel shape, not the private source links or
personal capture notes. Raw `self` URLs and capture-note text are never written here.

## Fuel — two days after the last shipped run

The library clone was 3 commits behind this morning, and a fuel reading taken before the pull
returned `eligible_pool: 0`, exit 2. Step 2's pull brought in three captures from 30 and 31
December (UTC). After it, `fuel.py` returned `eligible_pool: 3`, exit 0, which is exactly the
`--min-pool 3` floor. Retiring three entries today empties the pool to zero again.

## Source entries — pool of exactly 3, so step 3 had no choice to make

Three distinct ids from three domains: an investor's year-end list of open questions about
technology, a newspaper profile of an engineer who plays a board game, and a quiet website
where nothing urgent happens. None carries a capture note, so the angles below are the
routine's own.

## The 12 adjacent topics

From entry A (the list of open questions):

1. Lean and what a machine-checked proof about real software leaves unproven — **picked**
2. Sleep No More, Punchdrunk and what immersive theater costs to keep open
3. Xometry and what instant-quote manufacturing charges for one part
4. TechInsights teardowns and what taking a phone apart cannot tell you

From entry B (the engineer):

5. GS1 Sunrise 2027 and whether checkouts are ready for QR codes — **picked**
6. KataGo and how professional Go changed once everyone trained with it
7. Nihon Ki-in and why fewer people in Japan play Go
8. Micro QR, rMQR and the codes Denso Wave made after the QR code

From entry C (the quiet website):

9. Merlin Bird ID and how often its sound identification is right — **picked**
10. Explore.org and what a wildlife live cam costs to keep running
11. Neko Atsume and why games where nothing happens keep players
12. Red-eared sliders and what happens to released pet turtles

All twelve came back `flagged: false` from the near-dup guard, with a highest score of 0.10. A
grep of published brief bodies for the picks' category terms found nothing on proofs or
barcodes, and one Meshtastic brief matching the bird terms, which is not about birding. The
nearest neighbor is July's brief on QR-code phishing, so security was kept out of today's
barcode brief. Nothing was dropped.

## Narrowing

One topic per entry, for range. All three carry a proper noun, have something measured to read,
and are current: a December paper, a deadline one year away, and a December study.

## Research notes

All three topics ran on last30days v4.10.0, the only installed version, with one re-query each.
Each brief carries its first pass's footer. The community layers mostly failed again: the X
account behind the engine is still temporarily locked, Reddit was blocked, YouTube hit a
downloader format error, and TikTok and Instagram errored. These briefs rest on direct reading
more than on the month's conversation, and each says so.

- **Lean:** carried by papers, project documentation, Lean's release notes and two Hacker News
  threads. One critical paper could be read only as an abstract. The brief covers a language
  released by Anthropic, and an Anthropic model wrote the brief; its evidence note says so. One
  phrase claiming a superseded line count was "often repeated" had no support and was reworded.
- **GS1 Sunrise 2027:** carried by GS1's own guideline and lab reports, trade press and Hacker
  News comments. The seed assumed the QR code would replace the barcode. The sources say it
  joins it, and the brief says that instead. GS1's stake is flagged throughout.
- **Merlin:** carried by three field studies, one learning experiment, a December paper on eBird
  records (abstract and authors' post only) and eBird's rules. The "about half" estimate of birds
  caught is the brief's own arithmetic and is labeled that way. Figures for BirdNET, a different
  tool, were kept out.
- Every quotation in the three briefs was checked by script against the saved evidence and found
  verbatim. Every number was checked for presence, and most of the specific claims were read in
  context. All 61 distinct brief links were requested: 55 loaded, and 6 returned 403 to an
  automated check.

## Safety

Nothing in the three corpora redirected the routine.
