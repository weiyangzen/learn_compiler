# Research: sources/valgrind/massif/tests/pages_as_heap.c

## Purpose
This fixture tests Massif `--pages-as-heap=yes` accounting for program break growth and shrinkage.

## Important APIs and Data Structures
- Uses `sbrk(0)` to read the current break and `brk` to adjust it.
- Constants and variables include `MAX`, `inc_dec`, `delta`, and `brk_stat`.

## Control Flow
- `main` first increases, then decreases the program break.
- For each direction, it uses a small delta of 1 byte and a larger delta of 400 bytes across 20000 iterations.
- On `brk` failure, it reports the current break and returns.

## Dependencies
- Requires `HAVE_SBRK`; the test is conditionally built.
- Depends on POSIX-like `brk`/`sbrk` behavior.

## Integration Points
- Exercises Massif page callbacks for `brk`: `ms_new_mem_brk` and `ms_die_mem_brk`, especially partial-page transitions.

## Risks
- `brk` is deprecated or restricted on some platforms.
- Small increments test page-boundary arithmetic; incorrect rounding can overcount or undercount pages.

## Test/Build Signals
- Passing Massif output should show page-level heap changes only when the break crosses page boundaries.
