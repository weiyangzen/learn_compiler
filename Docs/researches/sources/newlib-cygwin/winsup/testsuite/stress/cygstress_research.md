# Research: sources/newlib-cygwin/winsup/testsuite/stress/cygstress

## Purpose
`cygstress` is a Bash driver for running selected `stress-ng` stressors under Cygwin. It classifies stressors by Cygwin status, applies timeouts and cleanup, and reports success/failure summaries suitable for manual or CI use.

## Important APIs and Data Structures
- `stress_tests` is an embedded table of stressor names, optional arguments, tags, and comments.
- Tags include `WORKS`, `WORKS,CI`, `FAILS`, `heavy`, `admin`, and `-----`.
- Options control CPU affinity, error handling (`cont`, `skip`, `exit`), force execution of heavy/admin tests, dry-run mode, repeat count, stress-ng path, timeout, verbosity, and workers.
- Functions: `usage`, `find_stress`, `stop_stress`, `ts`, and `stress`.
- Arrays track selected tests, per-test run counts, and per-test failures.

## Control Flow
The script parses options, validates numeric parameters, maps error mode, then parses selectors (`CI`, `WORK`, `FAIL`, or explicit tests). It checks for `stress-ng` and Windows `taskkill`, ensures no matching stress-ng process is already running, and transforms `stress_tests` with `sed` into `tag|test args` records. Selection logic includes matching tags, requiring `-f` for explicit heavy/admin runs, and rejecting unknown test names.

For each selected test and repeat run, `stress` creates a temporary directory and log file, builds a `stress-ng` command with verification, timestamps, timeout, optional taskset, and workers. A watchdog kills hung stress-ng processes via `taskkill`. After execution it detects hangs, leftover processes, leftover temporary files, unexpected output, and nonzero exit status. The outer loop honors skip-after-failure and exit-after-failure modes, then prints per-run and final summaries.

## Dependencies
- Bash with `set -e -o pipefail`.
- `stress-ng`, `taskkill`, `procps`, `sed`, `grep`, `tee`, and standard Unix utilities.
- Cygwin environment variables `TMP` and optional `LOGDIR`.

## Integration Points
This is a testsuite utility rather than compiled code. It bridges Cygwin POSIX shell tooling with Windows process cleanup through `taskkill`, and it encodes current stress-ng/Cygwin compatibility knowledge in the table comments.

## Risks
- The large embedded table is parsed by a strict regular expression; formatting changes can create syntax errors or silently omit tests.
- Killing by image name can affect unrelated `stress-ng.exe` processes.
- Hardware, privileges, system load, and Cygwin version can change stressor outcomes.
- Tags such as `FAILS` and comments are time-sensitive compatibility knowledge and need maintenance.

## Test/Build Signals
- Dry-run mode `-n` prints commands without executing them.
- Success and failure are emitted as `>>> SUCCESS`, `>>> FAILURE`, `>>> SKIPPED`, `>>> STOPPED`, and `>>> SUMMARY` lines.
- Exit status is `0` only if all selected executed tests pass.
