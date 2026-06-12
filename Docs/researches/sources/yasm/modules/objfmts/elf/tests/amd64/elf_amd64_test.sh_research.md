# Research: sources/yasm/modules/objfmts/elf/tests/amd64/elf_amd64_test.sh

## Purpose
This shell script invokes the shared object-output test harness for AMD64 ELF fixtures.

## Important APIs/Data Structures
The script calls `${srcdir}/out_test.sh` with test name `elf_amd64_test`, fixture directory `modules/objfmts/elf/tests/amd64`, description `elf-amd64 objfmt`, assembler options `-m amd64 -f elf`, and output extension `.o`.

## Control Flow
The script runs one command and exits with that command's status. It does not loop or post-process output itself.

## Dependencies
It depends on `srcdir` being set by the test environment, `out_test.sh` existing at that location, and the AMD64 fixture directory containing matching input and expected-output files.

## Integration Points
The script is registered in `tests/amd64/Makefile.inc` and ultimately included by the ELF tests makefile. It drives the `elf` object format's auto-selection of the AMD64 ELF module through `-m amd64 -f elf`.

## Risks
If `srcdir` is unset or the harness path changes, the script fails before testing assembler behavior. Because it uses `-f elf` rather than `-f elf64`, it also depends on correct module auto-selection for AMD64.

## Test/Build Signals
Exit status `0` means the harness accepted all AMD64 fixtures. Nonzero status reports fixture assembly or output comparison failure.
