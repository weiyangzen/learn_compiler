# Research: sources/yasm/modules/objfmts/win32/tests/gas/win32_gas_test.sh

## Purpose
This shell harness registers and runs the Win32 COFF object-format fixture group for `sources/yasm/modules/objfmts/win32/tests/gas`.

## Important APIs/Data Structures
Important command contract: `${srcdir}/out_test.sh win32_gas_test modules/objfmts/win32/tests/gas "win32 objfmt" "-f win32 -p gas" ".obj"; exit $?`. It delegates to `${srcdir}/out_test.sh`, passing a test name, source fixture directory, human-readable description, assembler flags, and expected output suffix.

## Control Flow
The script is straight-line shell: invoke `out_test.sh` with fixed arguments, then exits with the delegated status so the build system sees pass/fail directly.

## Dependencies
Depends on POSIX `/bin/sh`, `${srcdir}`, the repository `out_test.sh` helper, assembled fixtures in the same directory, and expected-output files distributed by the corresponding Makefile fragment.

## Integration Points
Referenced from `TESTS +=` entries in nearby `Makefile.inc` files and therefore participates in the automake test runner.

## Risks
The harness is brittle to path changes, renamed fixture directories, changed assembler flags, or altered output suffixes because it has no fallback discovery logic.

## Test/Build Signals
A zero exit status from `out_test.sh` is the build/test signal; nonzero status propagates as the fixture group failure.
