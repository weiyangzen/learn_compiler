# Research: sources/valgrind/exp-bbv/tests/arm-linux/ll.S

## Purpose
ARM Linux assembly fixture for exp-bbv that runs a deterministic, syscall-minimized version of the `linux_logo` program. It exercises a larger basic-block profile than the tiny loop tests by decompressing and printing logo/version/system text while avoiding live `/proc` and uname variability.

## Important APIs/Data Structures
The entry point is `_start`, not `main`, and it exits through raw Linux syscalls. It includes `logo.include`, which supplies compressed logo data, constants such as `N`, `F`, `P_BITS`, `THRESHOLD`, and static text/buffer symbols. Registers hold decompression state, output buffer pointers, and LZSS ring-buffer indexes.

## Control Flow
Startup loads data and BSS base addresses, then enters an LZSS decompression loop. Flag bits select either literal-byte output or offset/length copy from the sliding text buffer. After `done_logo`, the program writes the logo, builds formatted text lines with helper routines such as `strcat`, `find_string`, `num_to_ascii`, `center_and_print`, and `write_stdout`, and finally exits.

## Dependencies
Depends on GNU assembler ARM syntax, `logo.include`, Linux ARM syscall numbers, and helper labels/macros supplied by the included assembly data. It assumes static freestanding linkage with no C runtime.

## Integration Points
Built by the arm exp-bbv test makefile and run by `.vgtest` expectations outside this file. Its stderr/stdout/post outputs are normalized by the exp-bbv test filters and compared against expected files.

## Risks
Register allocation and ARM addressing modes are tightly coupled to the old hand-written code. Small instruction changes can alter basic-block vectors and expected counts. The file embeds fake/static system information to remain deterministic; reintroducing syscalls would destabilize tests.

## Test/Build Signals
Successful build requires assembling with the exp-bbv include path and freestanding flags. Passing signals are stable Valgrind exp-bbv output after filtering, stable logo stdout, and no unexpected raw syscall failures.
