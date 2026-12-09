# Changelog

## [1.6.1] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.6.0] - 2026-12-09

### Added
- Many more English cases: 363 crimes instead of 90, 325 suspects instead
  of 183, 183 places instead of 116 and 194 objects instead of 125, spread
  over the five themes. French content is unchanged.

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Because the English content grew, today's English Daily Challenge case
  changes once, and a Case for Two game code dealt in English gives the same
  case only when both readers run this version or later: a reader on an
  older version deals a different case from the same code.
- Content clean-up in both languages: characters still under copyright or
  trademark are gone (Hercule Poirot, Miss Marple, Tarzan, Zorro in English;
  Tintin and friends, Astérix, Obélix, Panoramix, Gaston Lagaffe, the Little
  Prince, Le Petit Nicolas, Babar, Fantômette, Maigret, Miss Marple, Pippi,
  Mary Poppins, Bilbo and Gandalf in French, with their cases and places),
  and so are Martin Luther King, Amelia Earhart and Captain Scott. They are
  replaced by public-domain characters (nursery rhymes and fairy tales in
  English; the Three Musketeers, Molière, commedia dell'arte and classic
  French novels in French) and by two explorers and a medieval abbess.
  English keeps 363 cases; French has 335 instead of 334. Because the lists
  changed, today's Daily Challenge case changes once in both languages, and a
  Case for Two code gives the same case only when both readers run this
  version or later.

## [1.5.0] - 2026-12-09

### Added
- Records (menu → Records): solo cases solved per level, the streak of days
  with at least one, and the best streak. A puzzle finished with a hint or
  with the solution shown does not count.
- A Daily Challenge solved is reported to the Dashboard, whose tile is then
  marked done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.4.7] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.4.6] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.4.5] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.4.4] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.4.3] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.4.2] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.4.1] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.4.0] - 2026-11-13

### Added
- Many more French cases: 334 crimes instead of 89, 311 suspects instead of
  176, 200 places instead of 116 and 192 objects instead of 112, spread over
  the five themes. English content is unchanged.

### Changed
- Because the French content grew, today's French Daily Challenge case
  changes once, and a Case for Two game code dealt in French gives the same
  case only when both readers run 1.4.0 or later.

## [1.3.0] - 2026-11-10

### Added
- Case for Two (FR Enquête à deux), a mode for two players with a reader
  each, listed under Tools → Games → Two readers. Both readers deal the
  same case from a five-digit game code (it carries the difficulty and the
  language) and share out its clues: each one shows half of them, and
  neither half is enough on its own. No hints in this mode. Needs
  game-common 1.16.0.

### Changed
- The case generator draws its clues in a fixed order, so every reader
  deals the same case from the same seed whatever its LuaJIT build. Today's
  Daily Challenge case changes once because of it.

## [1.2.1] - 2026-11-09

### Fixed
- A language tried once in the game's Language menu no longer sticks for
  good: the game follows KOReader's language (French when KOReader is in
  French), and a language picked in the game holds until KOReader's language
  changes. A language picked with an earlier version is forgotten once.

## [1.2.0] - 2026-11-05

### Changed
- Every case can now be solved by deduction on the grid alone, never by
  trying an answer to see if it breaks. Before, a case only had to have one
  answer: many Medium and most Hard cases (18 of 30 Hard cases measured)
  could not be finished without such a guess.
- The levels are graded by a built-in logic-grid solver: Easy needs a few
  deductions across grids, Medium at most 25 of them and some time-order
  reasoning, Hard at least 28 cross-grid and 15 time-order deductions. A
  clue is dropped from a case only if the case stays solvable that way.
- A "Generating…" progress bar shows if a Hard case takes a moment.
- The Daily Challenge case changes once with this version (same level and
  size, new clues).

## [1.1.3] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.2] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.
- Uses less memory: the case names and places load only for the language
  played, and are freed when the game closes.

## [1.1.1] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.1.0] - 2026-11-02

### Added
- Multiplayer mode: also listed as "Detective · multiplayer" under Tools →
  Games → Party & quiz, and switchable in the game (menu → Mode). The table
  investigates one case together; the clues come out one at a time (Next
  clue), anyone may accuse once per case (Accuse asks who is accusing). A
  wrong accusation rules that player out of the case; the first right one
  wins it and scores 1 point plus 1 per clue still hidden. A match is 1, 3,
  5 or 7 cases (Rounds) and ends on a final scoreboard. Players, their names
  and the match in progress are saved; the solo case is kept apart.
- Separate multiplayer rules (Rules opens the rules of the mode played, with
  a button to read the other mode's).

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: generated logic-deduction cases (3×3 easy, 4×4 medium,
  5×5 hard), each with exactly one solution and no redundant clue.
- Logic grid with one tab per pair of categories, auto-cross on a dot, Undo,
  tap-to-grey clues, two-step hints, Accuse (culprit, place, object), Show
  solution and a Daily Challenge.
- Cases in French and English (own Language setting), with famous suspects,
  monuments and objects (about 90 crimes and 180 suspects per language, five
  theme packs); interface in English, French, Spanish and German.
