# Research: sources/rust/compiler/rustc_mir_transform/src/function_item_references.rs

## Purpose
`function_item_references.rs` implements the `FUNCTION_ITEM_REFERENCES` MIR lint. It warns when code takes a reference or raw pointer to a function item in contexts where users often expect a function pointer, particularly `fmt::Pointer` formatting and `transmute`.

## Important APIs and Data Structures
- `FunctionItemReferences` implements `MirLint`.
- `FunctionItemRefChecker` is a MIR `Visitor` over call terminators.
- `visit_terminator` handles calls to `transmute` and calls whose generic bounds involve `fmt::Pointer`.
- `check_bound_args` maps function signature argument types and caller generic arguments to actual callsite types.
- `is_pointer_trait` identifies `fmt::Pointer` bounds.
- `is_fn_ref` detects references or raw pointers whose referent is `ty::FnDef`.
- `emit_lint` formats a cast suggestion using the function signature, ABI, safety, generic arguments, arity, variadic marker, and return shape.

## Control Flow
The visitor only inspects `TerminatorKind::Call`. For diagnostic-item `transmute`, it walks the first argument type and lints any nested function-item reference. For other direct `FnDef` calls, it examines caller bounds for `fmt::Pointer`, finds signature argument positions tied to the bound self type, instantiates those types with callsite generics, and lints if the instantiated type is a function-item reference. Macro-expanded operand spans are adjusted back to the callsite context before lint emission.

## Dependencies
The lint depends on MIR visitor APIs, type walking and instantiation (`EarlyBinder`, `GenericArgsRef`), diagnostic item lookup for `transmute` and `Pointer`, `itertools::Itertools` for suggestion formatting, and `errors::FnItemRef` for the emitted diagnostic.

## Integration Points
The lint root is pulled from the MIR source scope, matching other MIR lints. It integrates with the `FUNCTION_ITEM_REFERENCES` lint definition and shares diagnostics with `errors.rs`. It runs at MIR lint time rather than HIR lowering so it can observe call argument types after type checking.

## Risks
The main risks are false positives in macro expansions, incomplete detection of nested function-item references, and incorrect cast suggestions for generics, unsafe functions, non-Rust ABIs, variadics, or non-unit returns. The code avoids double-counting macro formatting by focusing on calls outside macro expansions and repairing spans when needed.

## Test and Build Signals
UI lint tests should cover `{:p}`-style pointer formatting, `transmute`, generic function items, raw pointers, references, unsafe/non-Rust ABI functions, variadics, and macro contexts. Suggestion text is a key regression surface because it is assembled manually.
