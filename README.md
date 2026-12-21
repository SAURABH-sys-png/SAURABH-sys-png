### Shipped

**DefenceRoger** · [defenceroger.com](https://www.defenceroger.com)

Exam prep for Indian Armed Forces aspirants. Official NDA and CDS previous-year papers run as free timed mock tests, with instant scores and detailed analysis. Also includes an entry-eligibility calculator and SSB interview guides.

**Vidyaroll** (code name Haazir) · [vidyaroll.pages.dev](https://vidyaroll.pages.dev)

- **App Store:** [Vidyaroll: College Attendance](https://apps.apple.com/in/app/vidyaroll-college-attendance/id6849298107)
- **Google Play Store:** Under review
- **Traction:** 4 colleges signed up for the trials

Both are closed source.

### Blunder Engine

[**blunder-engine**](https://github.com/SAURABH-sys-png/blunder-engine) is a UCI chess engine in C++17.

- 64-bit bitboards, with magic-bitboard lookups for bishop and rook attacks
- Iterative-deepening negamax with alpha-beta pruning
- Quiescence search and capture ordering
- Runs in any UCI GUI, or straight from the terminal:

```text
$ ./blunder-engine
uci
id name Blunder Engine
id author Blunder Engine contributors
uciok
position startpos moves e2e4 e7e5
go depth 5
info depth 1 score cp 24 nodes 60 time 0
info depth 2 score cp 12 nodes 568 time 1
info depth 3 score cp 24 nodes 6107 time 7
info depth 4 score cp 12 nodes 46519 time 67
info depth 5 score cp 20 nodes 447395 time 348
bestmove f1c4
