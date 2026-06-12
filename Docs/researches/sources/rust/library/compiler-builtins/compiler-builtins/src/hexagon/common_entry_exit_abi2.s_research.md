# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/common_entry_exit_abi2.s

## Purpose
This assembly file provides Hexagon ABI2 save/restore and deallocation helpers for callee-saved register ranges.

## Important APIs/Data Structures
It defines local macros `ABI2_FUNCTION_BEGIN` and `ABI2_FUNCTION_END`, then exports helpers for saving/restoring ranges from `r16` through `r27`, plus `__deallocframe`.

## Control Flow
Save routines store register pairs at fixed frame-pointer offsets and return. Restore-before-tailcall routines load the relevant pairs, deallocate the frame, and jump through `lr`. Normal restore routines load pairs and use `dealloc_return`. The routines are specialized by widest register range to avoid unnecessary loads/stores.

## Dependencies
It depends on Hexagon assembler directives, `fp`, `lr`, `memd`, `deallocframe`, and `dealloc_return` semantics.

## Integration Points
`hexagon.rs` includes this file for Hexagon targets. Compiler-generated code can reference these helper names for ABI2 prologue/epilogue lowering.

## Risks
The many near-duplicate ranges make copy/paste offset mistakes likely. ABI2 register preservation rules must stay aligned with the compiler backend.

## Test/Build Signals
Assembler success and Hexagon target execution are the primary signals. Symbol presence is also checked by link/symbol validation when the target is built.
