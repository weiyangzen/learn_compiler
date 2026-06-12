# Research: sources/rust/compiler/rustc_borrowck/src/renumber.rs

## Purpose

`renumber.rs` replaces regions appearing in MIR bodies and promoted bodies with fresh NLL inference variables. This prepares MIR type checking and region inference to solve lifetimes over region variables rather than the erased/free regions left in MIR types.

## Important APIs and Data Structures

- `renumber_mir()` is the entry point that visits promoted bodies and the main body.
- `RegionCtxt` records debug context for newly created regions, such as MIR `Location`, `TyContext`, free or late-bound names, existential names, placeholders, and unknown origins.
- `RegionCtxt::preference_value()` ranks debug contexts for SCC representative selection.
- `RegionRenumberer` implements `MutVisitor` and folds regions in types, generic args, regions, type-level consts, and const operands.

## Control Flow

`renumber_mir` constructs a `RegionRenumberer` and visits all promoted MIR bodies before visiting the main body. Every region found by `fold_regions` is replaced with `BorrowckInferCtxt::next_nll_region_var` using an existential NLL origin and a lazy debug-context closure.

The visitor skips `TyContext::ReturnTy` because the return type is later renumbered through the local declaration path. Other type contexts, generic args at locations, explicit regions, consts, and const operands are all folded and overwritten in place.

## Dependencies

This file depends on MIR `MutVisitor`, `TyContext`, `Body`, `Promoted`, `Location`, `ConstOperand`, type folding APIs, `NllRegionVariableOrigin`, `BorrowckInferCtxt`, `Symbol`, and tracing.

## Integration Points

Renumbering runs before MIR borrowck type checking collects constraints. The debug contexts are consumed by SCC/debug reporting in region inference and placeholder handling. It also ensures promoted constants participate in region variable creation consistently with the main MIR body.

## Risks

Skipping or double-renumbering return types can create unconstrained or duplicate region variables. The visitor must cover type-bearing MIR fields, generic args, and const operands so no stale region escapes into borrowck. The debug-context preference values influence representative selection and therefore diagnostic stability, even though they are not semantic solver data.

## Test and Build Signals

Signals include MIR borrowck tests with promoted constants, user type ascriptions, const operands containing regions, closure/coroutine bodies, and return types. Failures often surface as missing region variables, ICEs in universal-region lookup, unstable SCC representatives, or incorrect lifetime diagnostics.
