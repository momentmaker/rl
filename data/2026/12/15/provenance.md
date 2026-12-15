# Provenance — 2026-12-15

Redacted by design: this records the funnel shape, not the private source links or
personal capture notes. Raw `self` URLs and capture-note text are never written here.

## Fuel — the first shipped run since 23 November

The library clone was 4 commits behind `origin/master` this morning, and a fuel reading taken
before the pull returned `eligible_pool: 2`, exit 2. Step 2's pull brought in one new capture
from 14 December. After it, `fuel.py` returned `eligible_pool: 3`, exit 0, `span_days: 14`,
`capture_rate_per_day: 0.21`, which is exactly the `--min-pool 3` floor. Two of the three
entries were captured on 30 November, so the pool sat at two, below the floor, for two weeks.
Retiring three entries today empties the pool to zero again.

## Source entries — pool of exactly 3, so step 3 had no choice to make

Three distinct ids, no same-link twins, all three picked. They spread across three domains: a
free, no-account workout and bodyweight tracker; a Mac utility that sets a separate mirror or
extend mode for each device receiving the Mac's display; and a from-scratch iOS and Android
simulator sold by the minute. All three capture notes are one-line expressions of approval,
with nothing pointing to a specific question, so the angles below are the routine's own.

## The 12 adjacent topics

From entry A (an open-source workout tracker):

1. Hevy, Strong and who owns your workout log — **picked**
2. Auto-progression in lifting apps and whether the algorithms beat a spreadsheet
3. wger, Liftosaur and the open-source fitness apps people actually stick with
4. Strava's API restrictions and what fitness data portability means now

From entry B (a per-device display-mode utility for the Mac):

5. Sidecar and Universal Control, and what Apple's built-in second screen still can't do
6. BetterDisplay and HiDPI scaling on non-Retina monitors with a Mac — **picked**
7. DisplayLink on Apple Silicon and why base M chips cap external monitors
8. Vision Pro's Mac Virtual Display after the ultrawide update

From entry C (a from-scratch mobile simulator):

9. XcodeBuildMCP and how coding agents drive the iOS Simulator — **picked**
10. Corellium and virtualized iPhones for security research
11. Maestro and flaky mobile UI tests
12. Real-device clouds against emulators for mobile testing

All twelve came back `flagged: false` from the near-dup guard with empty `related()` lists.
A grep of published brief bodies for each candidate's proper nouns and category terms (Hevy,
Strong, Liftosaur, wger, Strava, Sidecar, Universal Control, BetterDisplay, HiDPI, DisplayLink,
XcodeBuildMCP, iOS Simulator, Corellium, Maestro, BrowserStack, progressive overload) found no
prior brief on any of them. The only hit was a passing Vision Pro mention in the 2026/06/21
provenance. Nothing was dropped. The three final titles score below the threshold against every
published topic, so `related()` returned no connections.

## Narrowing

One topic per entry, for range. Candidate 1 was preferred over auto-progression because it asks
what moves between apps, which a brief can answer from export pages and importer code, while
auto-progression claims are hard to check in a month of discussion. Candidate 6 was preferred
over Sidecar and DisplayLink because it names an entity with a public issue tracker and covers
both halves of the source entry's subject, scaling and virtual screens. Candidate 9 was
preferred over device clouds and Maestro because it is the freshest and has a named project.
The 2026/11/23 brief on Three.js already covered agents that cannot see what they drew, so this
one was steered to the mobile toolchain itself. Engine topic strings were kept short, title-shaped,
anchored on a proper noun, and free of ` vs ` and slashes.

## Research notes

All three topics ran on last30days v4.10.0, the highest installed version, which prints a new
badge format (`🌐 last30days · <topic> · <window> · v4.10.0`). Each topic used its one permitted
re-query, and each brief carries its first pass's footer. YouTube errored on every pass (a
downloader format failure), and TikTok and Instagram returned nothing. Reddit returned threads
through subreddit fallbacks, but reddit.com refused direct fetches, so threads quoted in the
briefs were read in full through the Arctic Shift archive.

- **Hevy and Strong:** second pass on `Strong workout app`, which was thin. Hacker News was all
  keyword collisions on "open source". Five of the r/Hevy threads and eight of the X posts are
  the vendor's own. The useful engine layer was GitHub, where 11 of 13 items are small apps
  adding Hevy or Strong CSV import. The brief is carried by Strong's help centre, Hevy's
  comparison page, privacy policy and developer site, Liftosaur's 12-app test (flagged as the
  publisher grading itself), importer pull requests and open-source repositories. Hevy's
  English help centre refused automated fetches, so its import rules come from its Spanish
  page. Cut: a StrongLifts pricing change and several third-party price claims, for want of a
  primary source.
- **BetterDisplay:** second pass on `macOS HiDPI scaling`. None of the Reddit threads mentions
  BetterDisplay, none of the Hacker News stories is about scaling, and about five of 24 X posts
  are on topic. The brief is carried by the app's GitHub issues and release notes, the
  developer's pricing and feature pages, Apple's Sidecar requirements and macOS 27.3 release
  notes, a 2018 Hacker News thread, and the READMEs of two new open-source alternatives. Cut:
  headsets as display targets (nothing in the window) and an unverified chip framebuffer claim.
  One explainer's description of the app as open source is cited only as an error.
- **XcodeBuildMCP:** second pass on `iOS Simulator coding agents`. The project was renamed in
  September, which the brief explains. Reddit and Hacker News were mostly collisions on
  "Claude" and "agents", and the web layer was on topic but largely vendor-written, which the
  brief flags inline. One Hacker News story in each pass and one X post concerned the source
  entry itself and were left out. The brief is carried by the project's releases, issues and
  commits via the GitHub API, npm download counts, SwiftLee's build measurements, Claude Code's
  simulator documentation, AWS's Mac documentation and tool READMEs. Apple's own page for its
  Xcode agent setup did not load, so Apple's side comes from secondary write-ups. Cut: an X
  post's token figures that conflict with the vendor's own documentation.
- Every quotation in the three briefs (134 of them) was checked by script against the saved
  evidence and found verbatim. A second, independent spot-check grepped eleven of the most
  specific numbers and phrases against the raw folders, and all were found.

## Safety

Nothing in any of the three corpora tried to redirect the routine. Vendor pages and READMEs
in the simulator corpus contain install commands addressed to readers and agents. They were
read as evidence and nothing in them was run. The display corpus included an automated
"trust report" comment on a Reddit item, which was off topic and ignored.

No leak remains: each brief was grepped for its source entry's address and product name before
the gate ran, and the two X posts promoting one source entry were left out of the fitness brief.
