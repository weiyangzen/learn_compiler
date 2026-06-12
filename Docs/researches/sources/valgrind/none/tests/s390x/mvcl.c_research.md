# Research: sources/valgrind/none/tests/s390x/mvcl.c

## Purpose
`mvcl.c` thoroughly tests Move Long (`MVCL`) results, register side effects, pad handling, and overlap behavior.

## Important APIs/Data Structures
`mvcl_regs` captures raw post-instruction registers, while `mvcl_t` normalizes address, length, pad, and condition-code fields. Helpers include `do_mvcl`, `result_from_regs`, `mvcl`, `print_buf`, and `run_test`.

## Control Flow
`mvcl` executes the instruction twice with unused register bits filled with zeros and ones, verifies unused bits and pad are preserved, and compares normalized results. `main` runs zero-length, padding, equal-source/destination, overlap, and exhaustive small-buffer offset/length combinations.

## Dependencies
It uses standard C allocation, memory, assert, integer, and formatting headers plus fixed s390x registers 2-5 and condition-code capture.

## Integration Points
This is a high-signal regression test for Valgrind's implementation of a complex string instruction with partial progress and condition-code results.

## Risks
The exhaustive final nested loop produces large output and many instruction executions. `malloc(len1)` with zero length and NULL addresses are intentionally part of edge-case coverage.

## Test/Build Signals
Successful runs print sections and result summaries without `FAIL:` lines. Build requires s390x `mvcl` support.
