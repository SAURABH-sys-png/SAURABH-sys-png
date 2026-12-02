I write C++ and Python: competitive programming, a chess engine, and two products with real users.

### Shipped

**DefenceRoger** · [defenceroger.com](https://www.defenceroger.com)

Exam prep for Indian Armed Forces aspirants. Official NDA and CDS previous-year papers run as free timed mock tests, with instant scores and detailed analysis. Also includes an entry-eligibility calculator and SSB interview guides.

**Vidyaroll** (code name Haazir) · [vidyaroll.pages.dev](https://vidyaroll.pages.dev)

College attendance that can't be marked by proxy. A student counts as present only if their own phone was in the classroom with the professor's. It's an Android app with a web dashboard for admins and professors, currently in a pilot at a university.

Both are closed source.

### DSA

[**DSA-J**](https://github.com/SAURABH-sys-png/DSA-J) holds every problem I've attempted since March 2026, in C++. Nothing gets tidied up afterwards, so wrong answers sit next to accepted ones.

| Platform   | Files |
|------------|------:|
| LeetCode   |   324 |
| Codeforces |   189 |
| CSES       |    63 |
| AtCoder    |    30 |

<sub>Counts as of December 2026.</sub>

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
```

Next up: a transposition table, repetition detection, and a measured rating.

### Smaller builds

- [time-control](https://github.com/SAURABH-sys-png/time-control): Git-style version control from scratch in C++
- [matrix-lib-cpp](https://github.com/SAURABH-sys-png/matrix-lib-cpp): matrix library and header-only logistic regression in C++17
- [best-present-route](https://github.com/SAURABH-sys-png/best-present-route): shortest routes with Dijkstra's algorithm
- [ai-plays-tic-tac-toe](https://github.com/SAURABH-sys-png/ai-plays-tic-tac-toe): minimax tic-tac-toe in C++
- [fsck-College](https://github.com/SAURABH-sys-png/fsck-College): pen plotter that turns images into handwriting, in Python
