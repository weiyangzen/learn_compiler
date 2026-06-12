# Research: sources/uclibc-ng/libc/string/sparc/sparc32/sparcv9b/memcpy.S

## Purpose
Adapts the SPARC64 memcpy implementation for 32-bit SPARC V9B builds by defining ABI/ASI macros before including the shared assembly source.

## Important APIs/Data Structures
Defines `ASI_PNF as 0x82`, `ASI_BLK_P as 0xf0`, `and XCC as icc`, `then includes "../../sparc64/sparcv9b/memcpy.S"`. The exported libc symbol comes from the included implementation.

## Control Flow
There is no standalone runtime body in this file. Assembly control flow is inherited from the included SPARC64 implementation after macro substitution.

## Dependencies
Depends on the referenced SPARC64 assembly file and on `_glibc_inc.h` being included by the top-level wrapper before this file is selected.

## Integration Points
Selected by top-level SPARC wrappers when `__WORDSIZE == 32` and `__CONFIG_SPARC_V9B__` is defined, allowing one optimized code body to serve V9B-capable 32-bit builds.

## Risks
The risk is ABI mismatch: the included SPARC64 code must remain valid under the 32-bit V9B macro environment, condition-code choice, and alternate-space identifiers.

## Test/Build Signals
Build a 32-bit SPARC V9B target and verify the included file assembles and exports the expected symbol. Runtime tests should match the non-V9B SPARC32 behavior.
