# Brick Bay 3D: Feature and Development Register

Status key: **T** = implemented and tested · **U** = implemented, not fully tested · **P** = partially implemented · **X** = proposed only.
"Tested" means headless Chromium scripted tests unless it says otherwise. There has been **no real child testing and no real tablet testing yet.**

## Versions
| Version | Date | File | Summary |
|---|---|---|---|
| 1.0 | 13 Dec 2026 | `brick-bay/versions/brick-bay-v1.0.html` | First release: 4 missions, Workshop, My builds (PR 3) |
| 1.1 | 13 Dec 2026 | `brick-bay/versions/brick-bay-v1.1.html` | Learning layer for ages 6 to 8, 2 new missions, Gemini art (PR 4) |

The live game is always `brick-bay/index.html`.

## Feature inventory (regression checklist)

### Core and engine (from 1.0, preserved)
| Feature | Status | Notes |
|---|---|---|
| Canvas 2D isometric renderer for missions | T | Each mission uses a fixed camera |
| WebGL-style mesh renderer for the Workshop (`engine()`) | U | Not changed in 1.1 |
| Fixed mission cameras, fitted to the screen size | T | Checked at 1280x800 and 800x1280 |
| Sound effects (Web Audio, synthesised) | U | No audio output in headless tests |
| Reduced-motion support (`prefers-reduced-motion`) | U | |
| Keyboard controls (1-4, Enter, U, T, ?) | U | |
| Mission progress save (`brick-bay-engineers-v2`) | T | Stars now cover 7 slots. Old 4-star saves load |

### Missions
| Mission | Status | Notes |
|---|---|---|
| 1 River Rescue: supports, deck, road, drive test | T | 1.1 replaced the single beam with an open-ended plank span (2, 4 and 6 planks make 8) |
| 2 Truck Tunnel: short or tall gate experiment, clearance test | U | Scripted flow not re-run in 1.1. The code path changed only in hint handling |
| 3 Harbour Light: widest to smallest stacking, light test | U | Bump-width badges on tiles |
| 4 Balancing Act: weights 1 and 2 on slots 1 to 3, torque = weight × distance | T | 1.1 added live number sentences (`2 × 3 = 6`) and `= < >` |
| 5 Rainbow Wall (new in 1.1) | T | 8 pattern levels (ABB up to ABCD), 3 or 4 bricks to fill, wrong colour wobbles off |
| 6 Mirror Garden (new in 1.1) | T | 3 to 5 pieces. Pick the matching piece, then the true mirror spot versus a decoy |
| Mission menu with art, stars out of 6 | T | |
| Story card per mission (skippable) | T | Shown once per session per mission |
| Victory card: lesson, effort praise, story moral | T | |

### Pip and voice
| Feature | Status | Notes |
|---|---|---|
| Speech on by default (en-GB, Web Speech API) | U | **Not verified on a real device.** Headless has no voices and falls back to "Follow the pictures" |
| Word highlighting while Pip speaks; tap a word to hear it | P | Uses speech boundary events when the device sends them, otherwise estimated timing. Timing not verified on Samsung |
| Reading helper: "child tries first" waits 4.5 seconds | U | Grown-up setting |
| Hint ladder: question, clue, answer and glow, then hand | T | Escalates on a wrong choice, a wrong spot, testing early, or 15 seconds idle (at most 3 nudges per step) |
| Effort and strategy praise (no "clever" or "smart") | T | |
| Pip remembers: review offer for a mission finished on an earlier day | T | |

### Workshop (from 1.0, preserved)
| Feature | Status | Notes |
|---|---|---|
| 32 piece types, 14 colours, build, paint, move, copy, erase | U | Not changed in 1.1 |
| Undo and redo, autosave draft | U | |
| Camera: drag orbit, pinch zoom, Closer, Farther, Spin, Top, Fit | U | Charter asks for fixed isometric with 90° turns. See roadmap |
| Build with Pip step plans, 4 example models | U | |
| My builds gallery (45 saves), JSON download and upload, photo | U | |
| Idea cards (17 open-ended challenges) | T | New in 1.1 |

### Wellbeing and grown-ups
| Feature | Status | Notes |
|---|---|---|
| Start screen with Play | T | Unlocks speech with the first tap |
| Rest reminder (default 20 minutes, snooze once, never locks) | T | |
| Grown-up corner (press and hold 2.5 seconds) | T | Minutes per day, skill dots, settings, teaching notes |
| Skill levels saved locally (`brick-bay-learn-v1`) | T | Simple per-skill scores, **not** the charter's 5-state evidence model yet |

## Proposed (X): see ROADMAP.md
Living island, Brick Shop, Cargo Express, Test Lab, Blueprints, Mirror Machine, Music Bricks, Word Builders, Robot Factory, Repair Crew, evidence model, profiles, export of learning data, wind-up key test loop, fixed isometric Workshop camera.
