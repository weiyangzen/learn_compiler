# Research: sources/rust/compiler/rustc_mir_transform/src/remove_zsts.rs

## Purpose
`RemoveZsts` removes operations on zero-sized places and converts zero-sized operands/debug values into zero-sized constants.

## Important APIs/Data Structures
The pass type is `RemoveZsts`; the worker is `Replacer<'a, 'tcx>`. Important helpers are `trivially_zst`, `known_to_be_zst`, and `make_zst`.

## Control Flow
`is_enabled` requires optimization level above zero. `run_pass` skips coroutine bodies to avoid layout query cycles, then visits debug info and basic blocks preserving CFG. The visitor turns ZST debug places into constants, rewrites ZST operands to `Operand::Constant(ConstValue::ZeroSized)`, and nops safe-to-remove statements whose target place is known ZST.

## Dependencies
The file depends on MIR visitors, type layout queries through `tcx.layout_of`, `TypingEnv`, `ConstValue::ZeroSized`, and coroutine detection APIs.

## Integration Points
It is a cleanup/optimization pass before codegen. It reduces unnecessary ZST traffic and helps later simplification remove inert statements.

## Risks
The cheap `trivially_zst` check deliberately avoids layout queries in common cases and avoids async-drop coroutine layout cycles. Incorrectly nopping a statement with side effects would be unsound, so only safe-to-remove assignments and marker-like statements are removed.

## Test/Build Signals
Signals include MIR optimization tests for ZST operands/statements, debug-info tests for ZST locals, coroutine/async-drop cycle regression tests, and codegen checks avoiding useless ZST operations.
