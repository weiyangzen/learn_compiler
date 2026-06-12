# Research: sources/valgrind/callgrind/tests/filter_stderr

## Purpose
`filter_stderr` is a shell pipeline that normalizes Callgrind stderr output for regression comparisons. It removes volatile banners, control hints, hardware-dependent cache warnings, and numeric counter values while preserving the structure of Callgrind summaries.

## Important APIs/Data Structures
- The script resolves its directory with ``dir=`dirname $0` ``.
- It starts by invoking the shared `../../tests/filter_stderr_basic` filter.
- `sed` removes the Callgrind banner/copyright block, the `callgrind_control` hint, and several CPU/cache warning lines.
- `sed` normalizes the `Collected:` line by removing numeric payloads.
- `perl -p -e` expressions strip numbers, commas, percentages, and read/write breakdowns from cache-reference, cache-miss, branch, mispredict, and rate lines.

## Control Flow
The script reads stderr from standard input, passes it through the shared basic Valgrind stderr filter, and then pipes the result through a sequence of `sed` and `perl` transforms. Each transform removes or rewrites one class of unstable output. The final stdout is used by the test harness for comparison against `.stderr.exp` files.

## Dependencies
The script requires `/bin/sh`, `dirname`, `sed`, `perl`, and the shared Valgrind test helper `sources/valgrind/tests/filter_stderr_basic` relative to the Callgrind test directory. Its regular expressions depend on the formatting emitted by `main.c` and `sim.c` for Callgrind startup, collection, cache, and branch summaries.

## Integration Points
- Listed in `Makefile.am` as `dist_noinst_SCRIPTS`.
- Referenced by Callgrind `.vgtest` files that need stable stderr comparisons.
- Shields expected files from host-specific cache auto-detection differences, CPUID warning differences, and run-to-run counter variation.

## Risks
The filter can hide numeric regressions by design, so tests using it validate output shape and presence rather than exact counts. If Callgrind summary text changes, the regexes may fail to normalize new formats or may overmatch unrelated lines. The banner removal range deletes from the Callgrind description line through the next nonempty matched line, so wording changes near startup should be reviewed with expected stderr output.

## Test/Build Signals
The script should be executable and included in distribution artifacts. A good signal is that Callgrind stderr comparisons remain stable across machines with different cache hierarchy detection, LL cache line sizes, and branch/cache totals. Failures usually appear as unexpected numeric lines, warning lines, or changed summary labels in `.stderr` diffs.
