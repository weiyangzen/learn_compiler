# Research: sources/rust/compiler/rustc_middle/src/mir/statement.rs

## Purpose

This file adds behavior and helper APIs for MIR statement-adjacent datatypes declared in `syntax.rs`: statements, places, projections, operands, rvalues, borrow/raw pointer kinds, arithmetic operators, and statement-level debug information. It is the operational companion to the mostly declarative MIR syntax file: callers use it to construct statements, compute place/rvalue types, classify projections and operands, preserve statement indices by replacing statements with `Nop`, and retain debug information when MIR rewrites delete assignments.

## Important APIs and Data Structures

- `Statement<'tcx>` stores `SourceInfo`, a `StatementKind<'tcx>`, and `StmtDebugInfos<'tcx>`. `Statement::new` constructs a clean statement, while `Statement::make_nop(drop_debuginfo)` replaces the statement kind with `Nop` without changing statement indices.
- `StatementKind<'tcx>` helpers include `name`, `as_assign`, `as_assign_mut`, and `as_debuginfo`. `as_debuginfo` currently recognizes `Assign(place, Rvalue::Ref(...))` to preserve local reference assignment information.
- `PlaceTy<'tcx>` pairs a type with an optional enum/coroutine variant index. Its `field_ty`, `projection_ty`, `projection_ty_core`, and `multi_projection_ty` methods are the central type-computation APIs for MIR places.
- `ProjectionElem<V, T>` helpers classify projections through `is_indirect`, `is_stable_offset`, `is_downcast_to`, `is_field_to`, `can_use_in_debuginfo`, `kind`, and `try_map`.
- `Place<'tcx>` and `PlaceRef<'tcx>` helpers expose base-local tests, projection iteration, prefix checks, local access discovery, deeper projection construction, field projection construction, and type computation from local declarations.
- `Operand<'tcx>` helpers synthesize function and unevaluated constants, create scalar constants, classify moves, convert moves to copies, extract place or constant payloads, identify `FnDef` constants, and compute operand type/span.
- `Rvalue<'tcx>` helpers classify removable rvalues, detect generic reborrows, and compute result type for all rvalue forms.
- `BorrowKind`, `RawPtrKind`, `UnOp`, and `BinOp` methods translate MIR semantic categories into mutability, HIR operators, overflow variants, pointer text, and result types.
- `StmtDebugInfos<'tcx>` wraps `Vec<StmtDebugInfo<'tcx>>` and supports push, clear, prepend, append, extend, local filtering, and deref access. `StmtDebugInfo` currently tracks `AssignRef` and `InvalidAssign`.

## Control Flow

Most functions are small classifiers or type computations built around exhaustive `match` expressions. `Statement::make_nop` is the main mutation path: it early-returns on an existing `Nop`, swaps the current kind to `Nop`, and, if debug information should be kept, derives a `StmtDebugInfo` from the old statement and appends it.

Place typing flows from a local declaration type into a projection fold. `Place::ty_from` starts with `PlaceTy::from_ty(local_decls[local].ty)` and applies `PlaceTy::multi_projection_ty`; each projection is handled by `projection_ty_core`. Deref/index/subslice/downcast/field/opaque-cast/unsafe-binder projections either structurally normalize the base type, delegate field type lookup, or update the variant index.

Rvalue typing similarly pattern-matches over every `Rvalue` variant. It delegates place and operand typing, constructs array/tuple/ADT/closure/coroutine/raw-pointer types, and relies on `BinOp::ty` and `UnOp::ty` for operator result rules. Debug-info collection and filtering are linear vector operations.

## Dependencies

The file imports MIR syntax and surrounding definitions through `super::*`, and uses `GlobalAlloc` from `super::interpret`. It depends heavily on `TyCtxt`, `Ty`, `GenericArg`, `Const`, `ConstValue`, `Scalar`, `PlaceElem`, `ProjectionElem`, `Local`, `FieldIdx`, `VariantIdx`, and local declarations supplied through `HasLocalDecls`. It also uses `CoroutineArgsExt` and `Unnormalized` for coroutine/field type handling, `DenseBitSet` for debug-info local retention, `tracing` for instrumentation/debug logging, and Rust standard ops traits for `StmtDebugInfos` deref behavior.

## Integration Points

`syntax.rs` declares the datatypes this file implements. `visit.rs` consumes the same statement, place, operand, and rvalue structures and relies on the classification of uses and places described here. `terminator.rs` uses `Operand`, `Place`, and operator/assert types defined in the same MIR syntax layer. Type computation integrates with compiler type context APIs and MIR transformation passes that need to validate or synthesize projections, operands, and rvalues.

The `make_nop` design is important for passes that delete statements while preserving `Location` statement indices. `StmtDebugInfos` integrates with MIR debug-info handling by allowing transformations to keep reference-assignment metadata even after the original assignment has become a no-op.

## Risks

- `PlaceTy::projection_ty_core` contains several `bug!`, `unwrap`, and assertion paths; malformed MIR projections or phase-incompatible projections can ICE.
- `PlaceRef::is_indirect_first_projection` assumes later MIR phases where deref can only appear first and only enforces that with a debug assertion.
- `Statement::make_nop(false)` only supports statements for which `as_debuginfo` returns `Some`; using it on other statement kinds will ICE.
- `Operand::const_from_scalar` checks scalar size in a debug assertion only, so release builds rely on callers to pass a type-compatible scalar.
- Rvalue removability is conservative around pointer provenance; changing memory-model assumptions could require revisiting `is_safe_to_remove`.
- Operator type helpers use equality assertions for operand types and can panic if called on invalid MIR.

## Test and Build Signals

No tests are defined in this file. Build coverage comes from Rust compiler crates that type-check these helpers and derive encoding, hashing, folding, and visiting traits. The explicit `static_assert_size!(PlaceTy<'_>, 16)` on 64-bit targets is a build-time layout signal. Practical validation comes from MIR validation, MIR transform tests, codegen/CTFE tests that exercise place/rvalue typing, and debug-info tests that depend on `StmtDebugInfos` retention behavior.
