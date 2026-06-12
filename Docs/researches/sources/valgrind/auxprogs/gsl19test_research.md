# Research: sources/valgrind/auxprogs/gsl19test

## Purpose
`gsl19test` automates a heavyweight validation run using GNU Scientific Library 1.9. It builds GSL, runs its verbose test programs natively and under Valgrind, and compares pass/fail counts to stress VEX CPU simulation.

## Important APIs/Data Structures
- Positional arguments provide the GSL tarball, compiler command, compiler flags, Valgrind command, and Valgrind flags.
- `runcmd()` logs command output to `log.verbose` and reports success or failure.
- `TESTS1` through `TESTS9` enumerate GSL test executables, combined into `ALL_TESTS`.
- `num_cpu` is discovered with `nproc` when available.

## Control Flow
The script validates exactly five arguments, detects CPU count, removes previous output, and initializes `summary.txt`. It untars, configures, builds, and runs `make check`; then it explicitly reruns all selected tests once natively into `out-REF` and once under Valgrind into `out-V`. It prints and records counts of `FAIL:` and `PASS:` lines for both outputs.

## Dependencies
It depends on a local `gsl-1.9.tar.gz`, POSIX shell utilities, GNU `tar`, `make`, a C compiler, optional `nproc`, and a working Valgrind invocation. It assumes GSL's test binaries and `GSL_TEST_VERBOSE=1` output conventions.

## Integration Points
This is an auxiliary regression tool rather than an Automake target in this file. It integrates with Valgrind validation by exercising many floating-point and numerical paths under `--tool=none` or other supplied Valgrind flags.

## Risks
- Output can be extremely large, about hundreds of MB per native/Valgrind run.
- Argument values are passed through `eval`, so quoting must be handled carefully.
- Only aggregate pass/fail counts are summarized; detailed differences require inspecting `out-REF`, `out-V`, and `log.verbose`.
- Native GSL failures can be platform-dependent and must not automatically be interpreted as Valgrind regressions.

## Test/Build Signals
Successful signals are completed untar/configure/build/check phases and comparable native versus Valgrind `PASS:` and `FAIL:` counts in `summary.txt`. Failures are visible through nonzero `runcmd()` phases, missing test executables, or divergent counts in `out-REF` and `out-V`.
