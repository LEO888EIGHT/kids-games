# Brick Bay 3D: Roadmap

There is one phase per pull request, and each one reports against charter section 25. Ideas from the ChatGPT charter, the Gemini spec and the Memory Harbour pilot are merged in below. The full design is in the design document: https://claude.ai/artifact/T1x78NT2MCeQ9wSx6pH17w

## Decisions already made
- Balance always uses **weight × distance**. The Gemini `checkBalance` sketch ignores distance, so it is not used.
- Missions use fixed cameras. The Workshop gets fixed isometric presets and 90° turn buttons, with free orbit behind an off-by-default switch.
- Keep the current renderer. Don't rewrite it.
- Children hear "bumps", not "studs".
- The Memory Harbour 0.1 pilot (`project files: brick-bay/stephen/`) is a test bed. It is not merged over the main game, and there is no second bridge engine.

## Phase 1: Foundation and stability (next)
- Full audit of v1.1, with Tunnel, Harbour and Workshop regression runs.
- Tablet controls: larger targets, a ghost preview before placing, drag-off-board to remove, Workshop camera presets and turn buttons.
- Separate child profiles (the 6-year-old and the 8-year-old), a versioned save schema, export and import including learning data, and clear "saved" messages.
- Pip dialogue manager: no overlapping speech, quiet mode, volume, a skip button on the bubble. Idle nudges become visual only.
- Grid view accessibility option (from Memory Harbour).

## Phase 2: Living world
- A small persistent island with fixed plots. "Keep my real bridge" saves a frozen copy of each kept build.
- **Orchard Loop** (first slice): Benny crosses her saved bridge, then shares apples equally into crates (cargo_orchard_6, cargo_orchard_12, cargo_transfer_12).
- Animals use structures, with simple vehicle routes.
- **Wind-up key test**: turning a key plays the build (ducks waddle, the truck drives, the lamp turns).

## Phase 3: Core maths
- Animal Cargo Express: equal groups, sharing and remainders.
- Brick Shop: budgets of 5, 10 and 20.
- Bridge spans from 10 up to 20, a live ruler, and estimation.
- Weight-Rescue Crane: subtraction, as in "need 12, have 19".
- Mirror Machine (auto mirror, then build and check), with horizontal lines.
- Harder balance (two-sided loads, targets up to 20).

## Phase 4: Adaptive learning
- Evidence model per skill (5 states, never mastery from one win), a retrieval scheduler, mission variations, Mystery Repair Crew, and a dashboard with real-world activities.

## Phase 5: Advanced thinking
- Test Lab, Mystery Blueprints, Robot Factory, Music Bricks, and Word Builders (with recorded British phonemes).
- Lighthouse Logic Beam (mirror bricks bend the light) and the Sorting Conveyor (sorting by attributes).

## Phase 6: Commercial readiness
- Art polish, accessibility review, devices, performance, save portability, security, educational validation, usability tests and packaging.
