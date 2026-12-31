---
ready: true
---
🎲 *Random Learning — 2026-12-31*

Three things that sound more certain than they are: a mathematical proof, a retail deadline, and a phone that names birds.

*1. Lean, and what a machine-checked proof about real software leaves unproven*
A proof shows that code matches a written statement. It can't show that the statement is what anyone wanted.

• *Google DeepMind's agents wrote about 4.0 million lines of Lean* proving security properties of Signal's compiled library. People still have to review about 30,000 lines of definitions. Group chats, multiple devices and timing leaks aren't covered.

• *Bugs cluster at the edges.* A 2017 study of three verified systems found 16 bugs: 11 in connecting code, none in the protocols themselves.

• *Specifications can be wrong.* A 2024 tool found ten specification bugs across six real verified systems.

• *The effort has moved.* seL4's proof took about 20 person-years. DeepMind reports about 20 person-weeks, and says the bottleneck is now specifications.

*2. GS1 Sunrise 2027, and whether checkouts are ready for QR codes*
It's a voluntary target for what checkouts can read by the end of 2027. The striped barcode stays.

• *Nobody has published a current readiness count.* The 68.5% laser-scanner figure still in circulation comes from a 2018-2019 study.

• *Real use is mostly fresh food and own-label goods.* Tesco moved 13 lines of sausages to QR codes alone in April. Woolworths in Australia uses a different square code, DataMatrix.

• *"40% less food waste" is an "up to" figure* from a GS1 case study that gives no method.

• *The likely annoyance is two codes on one pack.* Updated scanners handled it in lab tests. The one left without the update passed along stray QR codes.

*3. Merlin Bird ID, and how often its sound identification is right*
There's no general accuracy figure. The best field test I found covers one forest in Maine, with 2023 versions of the app.

• *86% of its detections were correct, against 92% for people.* But people logged 382 detections and Merlin 222.

• *12 of the 47 species it listed there were false.*

• *Mockingbirds caused about 31% of the false names* in a North Texas study.

• *Two phones side by side gave different lists* at 40 of 70 counts.

• *eBird asks you not to report a bird only Merlin heard* unless you've considered it independently. In the UK, checklists made with Sound ID report birds found by ear 26% more often, which is a link and not proof of cause.

_Sources: last30days across HN, GitHub, podcasts + web, plus direct reads of papers, standards, release notes and trade press. Reddit and X failed for all three. The Lean brief covers work by Anthropic, whose model writes these._
