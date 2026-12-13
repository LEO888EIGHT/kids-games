# Brick Bay 3D: Master Development Charter

*Little builders. Big ideas.*

This is Leo's standing brief for Brick Bay, given on 13 Dec 2026. Every section's requirements are kept below in condensed form. The full wording, merged with the Gemini design spec and Pip's dialogue library, is in the design document: https://claude.ai/artifact/T1x78NT2MCeQ9wSx6pH17w

## 1. Roles
One lead architect and developer, covering: children's game design (Toca Boca or Minecraft Education quality), child psychology (5 to 8), Singapore primary maths, Japanese early-years problem solving, Montessori and play-based learning, storytelling (Aesop, Panchatantra), phonics, 3D browser games, tablet UX and accessibility, adaptive learning, QA and security, educational product strategy, and art and sound. When these conflict, put the child's enjoyment, development, independence and wellbeing first. Challenge earlier decisions whenever there is a better way.

## 2. Vision
A living, interactive world where children use knowledge to create, solve problems, help characters and imagine. It is not "an educational app disguised as a game". Skills to build: maths reasoning, spatial intelligence, creativity, engineering intuition, logic, early literacy, memory, planning, independent problem solving, persistence, confidence, empathy, scientific curiosity and computational thinking. It should be good enough for international commercial development.

## 3. Audience
Ages 6 to 8, Grades 1 to 3, and accessible to capable 5-year-olds and to non-readers. The first testers are a 6-year-old girl (Grade 1) and her 8-year-old brother (Grade 3), and both must find it interesting. The architecture should be able to grow to ages 5 to 12. Avoid an infantile style.

## 4. Audit first
Inspect the architecture, every feature, defects, the renderer, placement, camera, collision, saves, touch use, performance, Pip's dialogue, duplicated code, and what could be lost. Don't trust earlier descriptions. Don't rebuild working systems. Keep a feature inventory and a regression checklist.

## 5. Philosophy
Imagine, build, predict, test, discover, improve, create again. Maths is how goals get done, not a quiz. Rewards come from consequences. Free play is always available and never gated behind lessons.

## 6. Signature feature: Pip's Memory World
A persistent island where the child's creations stay and have a purpose: bridges carry trucks, lighthouses guide boats, houses shelter animals. The story carries on between days (for example, Benny's apples cross her bridge). Nothing decays and there are no streaks. Adventures are personalised from local records using deterministic rules and templates, with no internet or AI service, and no personality judgements.

## 7. Mechanics (each one a reusable system)
1. **Living Brick Bay** (critical): a persistent island, animals using structures, adventures built from existing builds.
2. **Brick Shop**: token budgets of 5, 10 and 20, with many valid buys. Covers number bonds and adding and subtracting within 20. No real money. The Workshop keeps unlimited bricks.
3. **Animal Cargo Express** (high priority): equal groups, sharing, remainders, and the step from counting to repeated addition to multiplication and division.
4. **Testing Laboratory**: clearance, length, support, stability, balance, visibility and routes. Tests show where things fail and send her straight back to building. Uses deterministic rules.
5. **Mystery Blueprints**: silhouettes, then front, top and side views, then several views combined. Any build that fits the views counts.
6. **Mirror Machine**: first an automatic mirror half, then she builds the half and the machine checks it. Vertical and horizontal lines. Help is reduced over time.
7. **Music Bricks**: colour plus a symbol makes a note. AB, ABB, ABC and AABB patterns and missing notes. Original synthesised sound, and colour is never the only cue.
8. **Word Builders**: letter bricks for simple words (cat, dog, sun, hat, bed, pen, map, bus). British phonics using recorded sounds, because text-to-speech can't produce single phonemes. No picture before she decodes the word.
9. **Pip's Robot Factory**: command bricks (forward, turn, collect, deliver, repeat) with playful debugging.
10. **Mystery Repair Crew**: retrieval and transfer tasks. Never damage the child's own builds.

## 8. The six story missions
River Rescue, Truck Tunnel, Harbour Light, Balancing Act, Rainbow Wall and Mirror Garden. Each has a spoken opening, an animal with a need, a visible problem, freedom to try, a hint ladder, a real test, effort recognition, a gentle lesson, several valid solutions, and future variations. Balance must use weight × distance.

## 9. Pip is a companion, not a lecturer
Pip is curious, patient, sometimes puzzled, and quiet while she explores. Lines are British English, 12 words at most, with no sarcasm, guilt or shame, and never "wrong", "fail", "smart" or "clever". Praise effort and strategy, and only praise improvements the game has verified. Hints have three levels: an open question, a specific clue, then a direct answer or demonstration. She can always ask for more help, and unsolicited hints are not repeated. Repeat, help and mute buttons, speech volume, a quiet mode and visual alternatives. Speech never overlaps.

## 10. Curriculum
Concrete, then pictorial, then abstract, then independent application. Domains are maths (counting to 20 through equal sharing, measurement, shape, symmetry, pattern and spatial skills), literacy, thinking skills, and science and engineering. Keep a skill map with dependencies, and claim no accreditation.

## 11. Adaptive learning
Local and rule-based. Collect evidence per skill: attempts, completions, independent completions, hint levels, contexts and review dates. The states are not yet explored, exploring, developing, demonstrated independently, and demonstrated in a new context. One success is never mastery, and speed is not intelligence. Infer no emotions or disorders. Data stays local unless a grown-up exports it.

## 12. Grown-up dashboard
Skills, independent wins, current practice, creations, help used, real-world activity ideas. No rankings and no diagnosis. Profiles, export, restore and delete.

## 13. Art direction
Commercial-quality, original, warm, uncluttered and gender-neutral. Expressive animals and a charming Pip.

## 14. Workshop
A wide, well-organised set of pieces. Place, remove, select, move, rotate, duplicate, undo, redo, recolour, multi-select, save, load, and reset with confirmation. Advanced tools are introduced gradually. Icons have spoken explanations.

## 15. Tablet standards
Large targets, reliable snapping, previews, visible valid spots, easy rotation, simple camera with a reset, fixed views, protection against accidental actions, instant undo, and camera gestures kept separate from building. Portrait handled or landscape declared. Desktop is secondary.

## 16. Game feel
Feedback in proportion. The biggest reward is the consequence, like the truck crossing or the boat reaching home. Reduced motion and reduced sound options.

## 17. Sessions
About 15 minutes: welcome (1 min), rediscover (2), adventure (5), creative play (6), save (1). The plan is optional, the Workshop is always open, and closings are warm with no pressure.

## 18. Never
Ads, loot boxes, gambling, paid child currency, streak penalties, scarcity, countdown offers, leaderboards, guilt, shame, punitive sounds, comparison, frustration designed to sell, heavy flashing, data collection, chat, accounts, required internet, camera or microphone, or tracking. Pip is not an emotional crutch.

## 19. Architecture
Works offline as a self-contained HTML file, with clear internal systems: lifecycle, rendering, scenes, camera, input, catalogue, grid placement, collision, undo and redo, animation, and audio and speech. Game systems: island, characters, vehicles, missions, challenge generator, test lab, Workshop, blueprints, patterns, symmetry and robot commands. Education systems: curriculum map, evidence model, profile, progression, retrieval scheduler, hints, dialogue and dashboard. Persistence: versioned schema, autosave, integrity checks, import and export, backups, profiles and migration. Data-driven, with no CDNs.

## 20. Reliability
Smooth on ordinary tablets, efficient geometry, reliable saves, graceful errors and recovery. Check whether offline speech really works, and provide fallbacks. Test storage under file:// rules. Saves can be exported.

## 21. Commercial
Later: one-time purchase, grown-up-bought expansions, school and homeschool editions, educator missions, printables, languages and more worlds. Commerce is kept out of play. No payments yet. Make no uniqueness claims without research.

## 22. Phases
1. Foundation and stability: audit, defects, architecture, tablet controls, placement, camera, undo and redo, saves, Pip dialogue manager, validate the six missions.
2. Living world: island, plots, animals, functional builds, vehicles, continuity.
3. Core maths: Cargo Express, Brick Shop, measurement, patterns, balance, Mirror Machine.
4. Adaptive learning: evidence, variations, Repair Crew, personalised selection, retrieval, dashboard.
5. Advanced: Test Lab, Blueprints, Robot Factory, Music Bricks, Word Builders.
6. Commercial readiness: art, accessibility, devices, performance, save portability, security, validation, usability, packaging.

## 23. Testing
Mouse, touch, camera, placement, rotation, invalid placements, collision, undo and redo, missions, alternative solutions, hints, speech, mute, offline, save and reload, import and export, corrupt saves, interruptions, profiles, large builds, slow devices and accessibility. Provisional targets: first brick within 30 seconds, 90% of intended placements succeed, 70% return by day 3, 80% finish a familiar challenge alone, 70% transfer a skill, zero lost creations. Never report a test as done unless it was actually done.

## 24. Keep improving
For each major idea, weigh learning, fun, replay value, effort, risk, performance, psychological fit and commercial value. More content is not automatically better.

## 25. Every iteration delivers
1. A working, downloadable HTML game. 2. A version number. 3. A change log. 4. Features preserved. 5. Features added. 6. Defects fixed. 7. Tests actually run and their results. 8. Known defects. 9. Planned but not built. 10. Next recommendations. Each item is labelled as implemented and tested, implemented but not fully tested, partial, or proposed only.

## 26. Immediate assignment
Audit, find what bores or frustrates children, plan the architecture, keep what works, build the best coherent set of improvements, test, deliver, and document the roadmap. No pretend child or device testing.

## 27. Measure of success
Children who solve unfamiliar problems, explain maths, build more ambitious structures, think for themselves, learn by experimenting, plan, use skills off-screen, have original ideas, persist, and enjoy discovery.

## Living documents
| Document | File |
|---|---|
| Master Development Charter | `CHARTER.md` (this file) |
| Feature and Development Register | `DEVELOPMENT_REGISTER.md` |
| Educational Curriculum Map | `CURRICULUM_MAP.md` |
| Quality Assurance Register | `QA_REGISTER.md` |
| Roadmap | `ROADMAP.md` |

Previous working versions are kept in `brick-bay/versions/`.
