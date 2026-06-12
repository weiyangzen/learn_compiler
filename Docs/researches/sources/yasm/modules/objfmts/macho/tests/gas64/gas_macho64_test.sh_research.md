# Research: sources/yasm/modules/objfmts/macho/tests/gas64/gas_macho64_test.sh

## Purpose
This shell harness registers and runs the Mach-O object-format fixture group for `sources/yasm/modules/objfmts/macho/tests/gas64`.

## Important APIs/Data Structures
Important command contract: `${srcdir}/out_test.sh macho_test modules/objfmts/macho/tests/gas64 "GAS 64-bit macho objfmt" "-f macho64 -p gas" ".o"; exit $?`. It delegates to `${srcdir}/out_test.sh`, passing a test name, source fixture directory, human-readable description, assembler flags, and expected output suffix.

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
