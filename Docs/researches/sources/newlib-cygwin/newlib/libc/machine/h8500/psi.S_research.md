# Research: sources/newlib-cygwin/newlib/libc/machine/h8500/psi.S

## Purpose
Provides H8/500 helper thunks for partial-size integer extension and addition across data/extra/text pointer register pairs.

## Important APIs/Data Structures
Exports many generated symbols such as `__extpsisi*`, `__addpsi*`, and `__extpsihi*` via assembler macros. They operate on general registers and segment/control registers like `dp`, `ep`, and `tp`.

## Control Flow
Macros emit small routines that move segment registers into high words, zero-extend partial values, add low words with carry into high/segment parts, save temporary registers on the stack when needed, and return through `RET`.

## Dependencies
Depends on H8/500 assembler macro syntax, code-model `RET`, segment/control register instructions `stc/ldc`, and compiler helper naming conventions for PSI operations.

## Integration Points
Used by compiler-generated code for pointer-size integer conversions and additions on segmented H8/500 addressing modes.

## Risks
Risks include symbol-name macro generation, stack save/restore ordering, carry propagation across segment registers, and disabled code blocks for assembler preprocessor compatibility.

## Test/Build Signals
Assemble under both code models and compile programs using far/segmented pointer arithmetic to ensure helper references resolve and produce correct addresses.
