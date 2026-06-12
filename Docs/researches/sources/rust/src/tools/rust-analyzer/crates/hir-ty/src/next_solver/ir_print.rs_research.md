# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/ir_print.rs

## Purpose

This file implements `rustc_type_ir::ir_print::IrPrint` for selected next-solver IR types under `DbInterner`. It produces readable debug-style formatting for aliases, trait refs, predicates, function signatures, subtype/coerce predicates, normalization predicates, and pattern kinds.

## Important APIs and Data Structures

- `IrPrint<AliasTy<Self>>` and `IrPrint<AliasTerm<Self>>` print type aliases and opaque aliases with arguments.
- `IrPrint<TraitRef<Self>>`, `TraitPredicate<Self>`, `HostEffectPredicate<Self>`, and `ExistentialTraitRef<Self>` print trait-related forms.
- `IrPrint<ExistentialProjection<Self>>`, `ProjectionPredicate<Self>`, and `NormalizesTo<Self>` print associated type/projection normalization forms.
- `IrPrint<SubtypePredicate<Self>>` and `CoercePredicate<Self>` print relation predicates.
- `IrPrint<FnSig<Self>>` formats inputs and output.
- `IrPrint<PatternKind<DbInterner<'db>>>` formats range, OR, and not-null patterns.

## Control Flow

Each implementation delegates `print` to `print_debug`. Definitions that need names call `crate::with_attached_db` and look up `TraitSignature` or `TypeAliasSignature`. Alias and projection printers pattern-match solver definition IDs and panic if given an unexpected kind. Trait refs split the first generic argument as `Self` and print remaining arguments only when present. Function signatures split the last type as the output. Pattern printing matches directly on the pattern kind.

## Dependencies

The file depends on `hir_def::signatures::{TraitSignature, TypeAliasSignature}`, `rustc_type_ir::ir_print::IrPrint`, local `DbInterner`, `SolverDefId`, and `TermId`, plus the thread-local attached database helper.

## Integration Points

Formatting is used by debug output, diagnostics, tracing, and display of solver IR values that route through `rustc_type_ir` printing. It relies on `interner.rs` thread-local database attachment to resolve human-readable names.

## Risks

Several printers panic on unexpected definition kinds, so callers must only print compatible IR variants. Formatting allocates through `format!` and uses debug formatting for many nested values, making it better suited for diagnostics than stable user-facing output. Attached DB access must be established before name lookup.

## Test and Build Signals

Signals include readable debug output for aliases, trait refs with and without args, negative trait predicates, host-effect predicates, projection predicates, function signatures, and pattern kinds. Tests should also cover unexpected IDs if panic behavior is intentionally preserved.
