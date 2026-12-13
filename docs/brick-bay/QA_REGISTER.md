# Brick Bay 3D: Quality Assurance Register

Rule: only tests that were actually run are listed as run. Real-device and child tests are marked **not yet done** until they happen.

## Test log
| Date | Version | Test | Environment | Result |
|---|---|---|---|---|
| 13 Dec 2026 | 1.1 | Page loads with no script errors | Headless Chromium, file:// | Pass |
| 13 Dec 2026 | 1.1 | Scripted play at 1280x800 (landscape): start, story, River Rescue supports, counting, too-long plank wobble, 6 + 2 span, road, drive, win | Headless Chromium | Pass |
| 13 Dec 2026 | 1.1 | Same script at 800x1280 (portrait) | Headless Chromium | Pass, with screenshots reviewed |
| 13 Dec 2026 | 1.1 | Rainbow Wall: wrong colour wobble, full clear, star | Headless Chromium | Pass |
| 13 Dec 2026 | 1.1 | Mirror Garden: wrong spot (hint level rises, piece stays selected), full clear, star | Headless Chromium | Pass |
| 13 Dec 2026 | 1.1 | Balancing Act sums shown | Headless Chromium | Pass (visual check) |
| 13 Dec 2026 | 1.1 | Mission menu, grown-up corner, Workshop idea card render | Headless Chromium | Pass (visual check) |
| 13 Dec 2026 | 1.1 | Reload, then Pip remembers offers a mission from an earlier day | Headless Chromium | Pass |
| 13 Dec 2026 | 1.1 | Rest reminder appears after the limit | Headless Chromium (clock moved forward) | Pass |

## Not yet done
- Real speech output and word-highlight timing on the Samsung tablet and on desktop Chrome or Edge.
- Touch play on a real tablet (tap accuracy, pinch in the Workshop).
- Child testing with the 6-year-old and the 8-year-old.
- Truck Tunnel and Harbour Light full scripted runs on 1.1.
- Workshop regression (build, paint, move, copy, erase, undo and redo, save, load, export) on 1.1.
- Storage under strict browsers (Safari private mode, cleared site data).
- Low-performance device frame rate.

## Known defects and limitations (1.1)
| # | Issue | Severity | Plan |
|---|---|---|---|
| 1 | Word highlight timing is estimated when the device sends no boundary events, so it may drift | Low | Check on the tablet. Tune per-word timing |
| 2 | Idle nudges speak hints without being asked (at most 3 per step). The charter prefers no unsolicited repeats | Medium | Phase 1: replace with a visual nudge and keep spoken hints for the help button |
| 3 | Skill model is a single score per skill, not the charter's evidence model | Medium | Phase 4 |
| 4 | Workshop uses free orbit. The charter prefers fixed isometric with 90° turns | Medium | Phase 1: Workshop camera presets and turn buttons, with free orbit as an option |
| 5 | No separate child profiles, so two children share progress | Medium | Phase 1 or 4: profiles |
| 6 | Learning data is not included in the export | Low | Phase 1: versioned save export and import |
| 7 | Bridge span is always 8 | Low | Phase 3: spans of 10 to 20 |
| 8 | Balance targets go up to 6 only | Low | Phase 3: more targets and two-sided loads |
| 9 | File grew to about 362 KB because of embedded art | Low | Fine for Pages. Review in Phase 6 |
| 10 | Rainbow and Mirror scenes are fairly small in portrait | Low | Phase 1 layout pass |

## Acceptance targets (provisional, from the charter)
First brick within 30 seconds · 90% of intended placements succeed · 70% return by day 3 · 80% finish a familiar challenge alone · 70% transfer a skill · 0 lost creations.
