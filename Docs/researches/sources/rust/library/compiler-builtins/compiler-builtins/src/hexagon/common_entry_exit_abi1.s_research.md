# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/common_entry_exit_abi1.s

## Purpose
This assembly file provides Hexagon ABI1 helper routines for saving/restoring callee-saved register ranges around generated functions.

## Important APIs/Data Structures
It defines symbols such as `__save_r24_through_r27`, `__save_r24_through_r25`, `__restore_r24_through_r27_and_deallocframe_before_tailcall`, `__restore_r24_through_r25_and_deallocframe_before_tailcall`, and deallocating restore variants.

## Control Flow
Save helpers write register pairs to negative offsets from `fp` and tail-fall through to smaller save ranges. Restore helpers load register pairs, restore `lr` where required, deallocate the frame, and return or tail-call via `jumpr lr`.

## Dependencies
It depends on Hexagon assembly syntax and macros such as `FUNCTION_BEGIN`, `FALLTHROUGH_TAIL_CALL`, and `FUNCTION_END` included elsewhere.

## Integration Points
`hexagon.rs` includes this file with `global_asm!`, making the helpers available to Hexagon compiler-generated prologue/epilogue sequences.

## Risks
Frame-pointer offsets and fallthrough labels must match ABI1 conventions exactly. A wrong offset corrupts callee-saved registers or return state.

## Test/Build Signals
Hexagon assembly build success validates syntax/macros. Runtime correctness is indirectly signaled by Hexagon tests using functions that require these save/restore helpers.
