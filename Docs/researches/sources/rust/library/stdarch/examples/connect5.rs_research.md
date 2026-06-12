# Research: sources/rust/library/stdarch/examples/connect5.rs

## Purpose

This file is a self-playing Outer-Open Gomoku/Connect5 example used to demonstrate AVX-512 pattern matching through `core_arch`. It implements game state, move generation, minimax search with alpha-beta pruning, scalar pattern checks, and AVX-512 versions of the same key pattern checks.

## Important APIs/Data Structures

- `Color` represents `Black`, `White`, `Empty`, and `Border`; `Side` aliases `Color`.
- `Square` and `Move` are `i32` board indexes.
- Board constants define a 15x15 playable area embedded in a padded one-dimensional array of size `SQUARE_SIZE`.
- `DIRECTION` holds offsets for horizontal, vertical, and two diagonal line scans.
- `MAPMOVEVALUE` and `MAPMOVEIDX` map each square and direction into packed bitboard lanes.
- `Pos` stores `state`, side to move, and `bitboard: [[[i32; 16]; 2]; 3]` for color/direction pattern matching.
- `List` stores legal moves in a fixed-size array and can shuffle root moves with `rand`.
- Scalar pattern APIs include `check_pattern5`, `check_patternlive4`, `check_patterndead4`, and `check_patternlive3`.
- AVX-512 APIs include `pos_is_winner_avx512`, `check_patternlive4_avx512`, `check_patterndead4_avx512`, and `check_patternlive3_avx512`.

## Control Flow

`main` prints whether AVX-512 is available, then repeatedly creates an initial `Pos`, plays a fixed first move at `(1, 7)`, and uses `search` at depth 4 for subsequent moves. After each move, it prints the board and stops the game when `pos_is_end` reports a win or draw, then prints average time per move. The outer `loop` starts another self-play game indefinitely.

`Pos::init` fills border cells, marks playable cells empty, sets black to move, and initializes empty bitboards. `Pos::do_move` updates scalar board state, color bitboards, empty bitboards, and toggles turns. `gen_moves` scans every playable square and records empty positions.

`search` checks terminal states through AVX-512 routines when x86 feature detection succeeds, otherwise scalar routines. At depth zero it calls `eval`; otherwise it generates moves, optionally shuffles root moves, clones position state for each candidate, recurses with negamax alpha-beta bounds, and returns either the root best move or the best score.

`eval` scores tactical patterns such as live four, dead four, and live three for the active side and opponent, again dispatching to AVX-512 pattern routines when available.

## Dependencies

- `core_arch::arch::x86` or `core_arch::arch::x86_64` supplies AVX-512 and popcount intrinsics on x86 targets.
- `std::is_x86_feature_detected` gates runtime AVX-512 use.
- `rand::seq::SliceRandom` and `rand::thread_rng` shuffle legal moves.
- Nightly/internal features are enabled for x86/x86_64 via `stdarch_internal` and `stmt_expr_attributes`.
- Standard library time, printing, and comparison utilities support the demo loop.

## Integration Points

- Registered as the `connect5` binary in `examples/Cargo.toml`.
- Demonstrates the `core_arch` AVX-512 API surface in realistic packed-pattern code.
- Runtime dispatch is local: `check_x86_avx512_features` requires `avx512bw` and `popcnt`, while AVX-512 functions are annotated with `#[target_feature(enable = "avx512f,avx512bw,popcnt")]`.
- Scalar routines act as fallback behavior on non-x86 targets and x86 machines without required features.

## Risks

- The program runs forever because `main` contains an outer infinite loop.
- Feature detection checks `avx512bw` and `popcnt` but not explicitly `avx512f`, while the target-feature functions require `avx512f` too.
- Large hand-written bitboard mapping tables are difficult to audit and can silently corrupt pattern matching if a single entry is wrong.
- `do_move` assumes legal, empty moves and uses XOR to clear empty bits; duplicate or invalid moves would corrupt state.
- `search` clones full position arrays on every move and uses depth 4 over a large move set, so runtime can be high without AVX-512.
- There are no local `#[test]` checks in this file comparing scalar and AVX-512 results despite comments saying AVX-512 is tested against non-AVX-512 code.

## Test/Build Signals

- Manual run command in the header: `cargo +nightly run --release --bin connect5`.
- Runtime output indicates whether AVX-512 or scalar code is active.
- Successful execution should self-play games and print average move time.
- Build requires nightly features and the `core_arch` path dependency from the examples manifest.
- Meaningful AVX-512 validation requires x86/x86_64 hardware with the required features; otherwise only scalar fallback is exercised.
