---
ready: true
---
🎲 *Random Learning — 2026-12-15*

Three tools that sit between you and something you already own: a training log, a monitor, and a simulator on your own Mac.

*1. Hevy, Strong, and what a training log loses when it changes apps*
Strong exports a CSV and imports nothing: "exported files cannot be imported back into Strong." Its promise of "more export options" dates from April 2021.

• *Hevy's door opens one way, and only from Strong.* Saved routines don't come across, because Strong exports only completed workouts.

• *Of 12 apps tested by Liftosaur,* four had no file export, four exported but couldn't import, and four did both.

• *Nobody documents the CSVs.* Strong's has no weight unit, importers drop warm-ups and cardio sets, and unrecognised exercise names get "dropped with their sets unless mapped by hand".

• *The paywall sits on routines, charts and the API.* The raw log stays free to keep and export.

• *The new exit is an AI connector.* Hevy's November policy says disconnecting "does not automatically delete" what the connected service already received.

*2. BetterDisplay, and what HiDPI scaling on a non-Retina monitor costs*
Soft text on a 27" 1440p panel dates to 2018, when macOS dropped subpixel antialiasing. At about 109 PPI, that panel lost the most.

• *It fixes the menu, not the pixels.* HiDPI renders at twice the size and scales down. A 3440×1440 panel renders 6880×2880.

• *The famous feature is paid.* Flexible HiDPI scaling is Pro at $21.99 (perpetual). The 35k-star GitHub repo holds only a README and has no licence.

• *The costs land in WindowServer:* 75–95% GPU from a colour filter on a 5K2K ultrawide, and HiDPI modes lost after wake.

• *Virtual screens go where Sidecar won't,* from an iPad mini 2 to iPhones. Every such tool, including the free newcomers, rides the same private API.

*3. XcodeBuildMCP, and what it takes for an agent to drive the iOS Simulator*
It was renamed MobileBuildMCP on 23 September. Over the next month the old npm name drew 318,557 downloads against 15,184 for the new one, and nothing has been committed since 22 October.

• *On iOS 27, taps report SUCCEEDED and do nothing.* A bot closed those issues for inactivity.

• *Screen reading is a token fight.* A text list of a sign-in screen is about 70 tokens against about 40,000 for the full accessibility tree, but clipped text still needs a screenshot.

• *Apple's own Xcode MCP saves a fixed few seconds per build,* and returns under 2 KB on a failed build against up to 1.6 MB of raw log.

• *Locally the Mac gives out first.* One team turned off 164 simulator services. In the cloud it's $0.02–$0.10 a minute, at 8–26 seconds an agent step, while Mac hosts lease for 24 hours minimum.

_Sources: last30days across Reddit, X, HN, GitHub + web, plus direct reads of issue trackers, docs and threads. YouTube errored for all three._
