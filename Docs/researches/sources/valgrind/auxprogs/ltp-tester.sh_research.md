# Research: sources/valgrind/auxprogs/ltp-tester.sh

## Purpose
`ltp-tester.sh` runs LTP syscall tests natively, under Valgrind `--tool=none`, and under Memcheck, then compares outputs and records automake-style logs for analysis and Bunsen import.

## Important APIs/Data Structures
- Required environment: `LTP_SRC_DIR`.
- Optional environment: `LOGDIR`, `VALGRIND`, `PARALLEL_JOBS`, and `TESTS`.
- `VGARGS="-q --vgdb=no"` disables vgdb-sensitive behavior.
- `doTest()` is the per-executable worker and writes `log1*`, `log2*`, `log3*`, `.log`, and `.trs` files.
- `ltp-error-patterns.txt`, `ltp-excludes.txt`, and optional `filters/<exe>` alter validation.

## Control Flow
The script validates `LTP_SRC_DIR`, initializes a clean log directory, exports reproducible LTP output settings, and selects either named `TESTS` or the full syscall executable list minus excludes. It launches `doTest` jobs in parallel, throttled by `PARALLEL_JOBS`. Each worker runs native, `--tool=none`, and Memcheck forms; concatenates logs; optionally filters Valgrind output; fails the test on nonempty filtered Valgrind logs, known error patterns, or stderr diffs; and writes `.trs` results. After all jobs finish, it prints a summary by counting `.trs` results.

## Dependencies
It depends on Bash, LTP's syscall test layout, `find`, `sort`, `grep`, `diff`, `tee`, `awk`, `nproc`, the configured Valgrind binary, and Valgrind-local filter and pattern files.

## Integration Points
The script creates log shapes compatible with automake and Bunsen. It integrates with `ltp-apply-patches.sh` for test-tree preparation and with Valgrind in-place builds via the default `$LTP_SRC_DIR/../../../vg-in-place`.

## Risks
- Parallel jobs can overload IO-heavy systems or expose test interference between LTP cases.
- The job throttle uses `jobs -l | wc -l` with a `-gt` comparison, allowing one more job than the nominal limit.
- Native and Valgrind stderr must match exactly, so nondeterministic LTP output can cause false failures.
- `TESTS` matching uses grep-derived path suffixes and can surprise if test names overlap.

## Test/Build Signals
Primary signals are per-test `.trs` files containing `:test-result: PASS` or `FAIL`, `test-suite.log`, individual `$exe.log` files, and the final summary. A clean run has no `log2.filtered` content, no matches from `ltp-error-patterns.txt`, and no unexpected stderr diffs.
