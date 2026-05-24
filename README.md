# Magic Square Academy

Phase 11 browser-based fantasy math puzzle RPG with cinematic polish, offline teacher tools, and a real boss adventure system, built with plain HTML, CSS, and vanilla JavaScript.

## Run Locally

Open `index.html` directly in any modern browser. No install, backend, build step, account system, Firebase, or database is required.

## GitHub Pages

1. Push this folder to a GitHub repository.
2. In GitHub, open **Settings > Pages**.
3. Choose the branch that contains `index.html`.
4. Set the source folder to the repository root.
5. Save, then open the published Pages URL.

## Project Structure

```text
/index.html
/css/style.css
/js/game.js
/js/generator.js
/js/ui.js
/js/storage.js
/js/effects.js
/assets/
```

## Included Features

- Polished fantasy academy dashboard with animated magical background.
- RPG world map progression with XP-locked realms, glowing pathways, floating islands, and unlock messaging.
- Realms: Apprentice Hall, Crystal Sanctum, Arcane Forest, Frostspire Peak, Inferno Citadel, Storm Temple, Shadow Archives, Celestial Observatory, Emerald Wilds, and Void Citadel.
- Realm modifiers including frozen cells, lightning distractions, hidden totals, timed pressure, and cursed/fogged cells.
- Challenge modes: Puzzle Gauntlet, Speed Trial, No Hint Challenge, Endless Mode, and Daily Elite Challenge.
- Light skippable story popups for the academy intro, realm lore, unlocks, boss dialogue, and victories.
- Expanded companion collection with levels, rarities, and passive bonuses.
- Upgradeable spell system with Reveal Rune, Freeze Time, Purify Row, Double XP, and Shield. Spell levels reduce costs and cooldowns.
- Selectable player titles, animated-style badge chips, rare reward drops, XP rain, and richer win summaries.
- Expanded achievements for streaks, 100 solves, no-mistake runs, 5x5 speed clears, boss wins, endless milestones, and Daily Elite.
- Cinematic loading veil, scene wipes, realm-entry transitions, impact flashes, and animated encounter presentation.
- Animated realm atmospheres with snow, auroras, embers, lightning, forest motes, and void rune effects.
- Capped combat/reward effects for spell sparks, combo bursts, XP rain, boss rage, shield impact, and low-HP feedback.
- Accessibility settings for motion and particle intensity, high contrast, reduced motion, text scaling, color-friendly indicators, music volume, and sound volume.
- Cinematic boss adventure system with Frost Queen, Chaos Wizard, Prime Dragon, Void Oracle, and Storm Colossus.
- Multi-round boss combat: correct placements and solved squares deal damage, combos charge mana and boost damage, mistakes trigger attacks, and HP loss can end encounters.
- Three escalating boss phases with rage-state visuals and boss-specific attacks: freezes, distortions, prime curses, illusions, and lightning locks.
- Combat spells: Fireball, Arcane Blast, Shield, Purify Curse, Reveal Rune, Freeze Time, Mana Surge, and Double XP.
- Boss arena HUD with portraits, player HP, boss HP, phase display, combo meter, floating damage text, dialogue, victory rewards, and defeat/retry flow.
- Profile battle record with encounters, wins, total damage, best combo, and recent battle history.
- RPG profile screen showing wizard title, XP bar, unlocked realms, active companion, spell inventory, achievement count, and rank.
- Offline Teacher Mode for Academy Masters with assignment builder, puzzle generator, worksheet printing, answer keys, class challenge codes, and local progress exports.
- Assignment options for puzzle size, difficulty, puzzle count, hints allowed, time challenge, student name, and assignment title.
- Printable student worksheets with clean grids, magic sums, instructions, name/date lines, and print-only styling.
- Separate printable answer keys with full solved grids.
- Offline class challenge codes that reproduce exact assigned puzzles using deterministic seeds.
- Student challenge import from the World Map, local assignment completion tracking, final scoring, and local result saving.
- Local progress report and CSV/text export with student name, assignment title, puzzle size, difficulty, completion, time, moves, hints used, score, and date.
- World map realms for 3x3, 4x4, and 5x5 puzzle sizes.
- In-trial size selector for 3x3, 4x4, and 5x5 puzzles.
- Difficulty selector for Easy, Medium, and Hard.
- Dynamically generated valid magic squares with randomized rotations, reflections, hidden cells, and puzzle layouts.
- Stable click/tap rune selection and click/tap cell placement.
- Selection safeguards that clear the selected rune after placement, reset, hint, check, Escape, and background cancel.
- Right-click or second-click cancellation for selected numbers.
- Editable placed numbers can be removed by tapping them.
- Custom pointer/touch dragging from the bank to the board and from one editable cell to another.
- Undo, Clear Board, and How to Play tutorial controls.
- Automatic win detection after placement using filled-board, uniqueness, row, column, and diagonal validation.
- Reorganized right-side action panel with primary actions separate from Live Totals.
- Smart staged hints: guidance first, stronger guidance second, reveal on the final hint.
- Daily Challenge with deterministic date-seeded puzzle, bonus rewards, and local streak tracking.
- First-play tutorial, save-and-continue prompt, richer achievements, and upgraded win stats.
- Native browser transfer APIs are intentionally not used, keeping rune movement stable after placement.
- Locked givens, number bank, live row/column/diagonal totals, hints, reset, check answer, and new puzzle controls.
- Hint animations, placed-number animations, hover glow, and win celebration stars.
- Local-only progression using `localStorage`: XP, level, stars, puzzles solved, best time, rank, achievements, unlocked realms, companions, companion levels, spell levels, boss unlocks/victories, combat statistics, selected titles, badges, assignments, and local reports.
- Achievements: First Victory, Hint Master, No Hints Used, Fast Solver, Daily Challenger, 5x5 Champion, Perfect Week, and Boss Breaker.
- Optional subtle synthesized audio with mute toggle.
- Built-in generator tests from the Settings tab.
- Responsive layout for desktop, tablet, and mobile.

## Validation

The generator includes tests that verify rows, columns, diagonals, magic sums, and unique numbers for generated 3x3, 4x4, and 5x5 squares. Open Settings and click **Run Generator Tests**.
