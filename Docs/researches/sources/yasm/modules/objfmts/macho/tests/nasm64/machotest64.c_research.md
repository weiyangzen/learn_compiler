# Research: sources/yasm/modules/objfmts/macho/tests/nasm64/machotest64.c

## Purpose
Runtime C companion for `machotest64.asm`. It declares assembly exports, invokes test functions, mutates shared data/common symbols, and prints expected values so link and relocation behavior can be checked end to end.

## Important APIs/Data Structures
Important APIs/data are C `extern` declarations for assembled functions and objects, `main(void)`, and `printf` checks over exported strings, function pointers, self pointers, integers, and common storage.

## Control Flow
Program flow calls the rotate function with known inputs, validates exported string data, initializes global/common integers, calls the assembly `greet` routine, then compares function and self-pointer exports.

## Dependencies
Depends on `<stdio.h>`, the platform C compiler/linker, and object files produced from the sibling assembly fixture with matching symbol naming and calling convention.

## Integration Points
Linked by the object-format test workflow as an executable companion to the assembled object, giving coverage beyond static object-byte comparisons.

## Risks
Calling-convention, symbol-prefix, pointer-width, or platform ABI differences can produce failures unrelated to object writer bytes. The printed checks assume the target platform can execute the generated object format.

## Test/Build Signals
Successful compile/link plus expected printed values are the test/build signals; linker failures expose missing exports or relocation records.
