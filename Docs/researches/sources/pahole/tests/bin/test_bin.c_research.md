# Research: sources/pahole/tests/bin/test_bin.c

## Purpose
`test_bin.c` is a compact C fixture for BTF function encoding tests. It defines functions with scalar arguments, unpacked struct-by-value arguments, and packed struct-by-value arguments to exercise cases where parameter location can be certain or uncertain.

## Important APIs/Data Structures
The file defines `struct test_bin_struct` and packed `struct test_bin_struct_packed`. It declares and defines `test_bin_func_ok()`, `test_bin_func_struct_ok()`, `test_bin_func_struct_on_stack_ok()`, and `test_bin_func_struct_on_stack_ko()`, all marked `noinline`.

## Control Flow
`main()` creates one unpacked and one packed struct instance, calls all four functions, and returns zero. Each function returns a sum involving its parameters so the compiler keeps the arguments meaningful while still generating simple code.

## Dependencies
The source includes `<stdio.h>` for `NULL` availability and uses GCC-style attributes for `noinline` and packed layout.

## Integration Points
The adjacent Makefile compiles it with `-g`, and `btf_functions.sh` runs `pahole` and `pfunct` on the resulting binary. The packed struct case is used to validate that BTF encoding skips functions with uncertain parameter location when appropriate.

## Risks
The macro `#define __packed __packed` relies on compiler handling of the `__packed` attribute spelling; portability outside GCC-compatible compilers is limited. Optimizer or ABI differences can alter whether the intended function is skipped, especially across architectures.

## Test/Build Signals
Successful compilation with debug info is required. The downstream signal is that `btf_functions.sh` observes expected DWARF/BTF prototype matches and a legitimate skip for the packed-by-value stack argument case.
