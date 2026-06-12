# Research: sources/rust/compiler/rustc_mir_build/src/builder/custom/parse/instruction.rs

## Purpose

`instruction.rs` parses the instruction-level pieces of custom MIR: statements, terminators, rvalues, operands, places, statics, unwind actions, and integer literals. It translates THIR expressions and special diagnostic-item calls into `StatementKind`, `TerminatorKind`, `Rvalue`, `Operand`, and `Place`.

## Important APIs and Data Structures

- `parse_statement` recognizes storage liveness, `assume`, `set_discriminant`, and assignments.
- `parse_terminator` recognizes return, goto, unreachable, unwind terminators, drop, call, tail call, and THIR `match` as `SwitchInt`.
- `parse_rvalue` covers MIR-specific calls such as `mir_discriminant`, cast helpers, `mir_checked`, `mir_offset`, and `mir_ptr_metadata`, plus THIR borrow, raw borrow, binary, unary, repeat, cast, tuple, array, and ADT forms.
- `parse_operand` handles `mir_move`, statics, constants, and copy-from-place fallback.
- `parse_place_inner` recursively lowers locals and projections: field, variant downcast, deref, index, and THIR field access.
- `parse_call`, `parse_tail_call`, `parse_match`, `parse_unwind_action`, `parse_return_to`, `parse_static`, and `parse_integer_literal` provide focused subparsers.

## Control Flow

Each public parser uses `parse_by_kind!` to match a THIR expression after scope removal. Statement parsing is direct: diagnostic calls produce MIR statement variants, while THIR assignment parses an lhs place and rhs rvalue. Terminator parsing branches by custom MIR helper call; function calls expect the first argument to be an assignment whose lhs is the destination and rhs is a THIR call expression.

`parse_match` requires the final arm to be a wildcard default and all earlier patterns to be constants. It converts constant values to switch bits and arm bodies to target blocks. Rvalue parsing handles custom helper calls first, then normal THIR expressions, and falls back through `parse_operand` to `Rvalue::Use`. Place parsing recurses from projections to base locals, computing field types when needed.

## Dependencies

The parser depends on MIR types (`StatementKind`, `TerminatorKind`, `Rvalue`, `Operand`, `SwitchTargets`, `UnwindAction`, `PlaceElem`), THIR forms, ABI indices (`FieldIdx`, `VariantIdx`), scalar/constant interpretation, `mir_cast_kind`, and `as_constant_inner` from the normal expression builder. It uses `local_map` and `block_map` established by `parse.rs`.

## Integration Points

This file is the instruction parser used by `parse_block_def` in `parse.rs`. It bridges custom MIR syntax helper items such as `mir_call`, `mir_move`, `mir_field`, and `mir_unwind_cleanup` into the same MIR data structures produced by normal lowering. Its `parse_operand` reuses normal constant lowering, so literal semantics remain aligned with the standard builder.

## Risks

Several parse paths assume a very specific helper-call signature and argument order. `parse_place_inner` must keep projection type computation correct for fields and variants, or later MIR validation can see wrong place types. Switch parsing only supports constant-pattern arms plus a wildcard final arm. Integer literal parsing evaluates bits immediately with `typing_env`, so unsupported or unevaluable constants will fail during parsing.

## Test/Build Signals

Signals include custom MIR tests for every helper call, function and tail-call syntax, unwind actions, statics, casts, aggregate rvalues, switch arms, and projections. Build breakage can occur if MIR terminator fields, cast kinds, THIR expression variants, or diagnostic item symbols change. MIR validation is the important downstream signal for malformed places, destinations, unwind targets, and aggregate field operands.
