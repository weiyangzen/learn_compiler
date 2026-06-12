# Research: sources/make/tests/thelp.pl

## Purpose
Portable helper command used by GNU Make tests to perform small filesystem, environment, timing, and process actions without depending on shell-specific behavior.

## Important APIs/Data Structures
The main API is the `op($op, $nm)` dispatcher. Supported operators include `out`, `raw`, `env`, `file`, `dir`, `rm`, `wait`, `exist`, `noexist`, `tmout`, `sleep`, `term`, and `fail`. Global state includes `$quiet` and `$timeout`.

## Control Flow
The script optionally consumes `-q`, then processes arguments as operator/value pairs. Each operator performs its action, emits deterministic output unless quiet suppresses nonessential output, and either returns success, exits with a requested failure code, or dies on invalid state. `wait` polls until a file exists or the timeout expires.

## Dependencies
Depends on Perl core file operations, environment access, `kill`, `sleep`, `time`, and `select` for fractional polling.

## Integration Points
Referenced from Make tests through the `#HELPER#` substitution in `run_make_tests.pl`, giving recipe tests a cross-platform tool for creating files, waiting for synchronization points, or simulating failures.

## Risks
Risks include race-sensitive polling in `wait`, platform-specific signal semantics in `term`, and quiet mode changing expected output. The file/directory operations use simple relative paths, so tests must isolate working directories correctly.

## Test/Build Signals
Signals are test cases that use `#HELPER#` in recipes and compare exact output. Timeout and parallelism tests are especially sensitive to this helper's timing behavior.
