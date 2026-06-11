# Research: sources/mold/third-party/tbb/examples/task_group/sudoku/sudoku.cpp

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/examples/task_group/sudoku/sudoku.cpp`
- Purpose: example Sudoku solver showing `oneapi::tbb::task_group` fan-out search with optional early cancellation and thread-count control via `global_control`.
- Important symbols: `board_element { solved_element, potential_set }`; global knobs `find_one`, `verbose`, `nSols`, `init_values`; helpers `calculate_potentials`, `examine_potentials`, `valid_board`, `partial_solve`, `solve`.
- Dependencies: TBB runtime (`task_group`, `tick_count`, `global_control`) plus example CLI helpers from `common/utility/*`.
- Integration role: standalone demo binary that either uses a built-in puzzle or loads 81 integers from a file, then benchmarks solving across a thread range.
- Risks: heavy reliance on globals makes the program non-reentrant; `partial_solve` recursively spawns tasks and copies whole boards, so branching overhead can dominate; lambda uses `const_cast` on a copied `std::vector`, which is safe here but stylistically brittle; `first_potential_set` advances linearly and is not a heuristic choice.
- Study notes: `potential_set` is a 9-bit mask, and singleton detection is implemented with explicit `case 1/2/4/.../256` instead of bit math; early pruning comes from repeated singleton propagation before parallel branching.
