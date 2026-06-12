# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/inhabitedness.rs

## Purpose
This file determines whether a type or enum variant is visibly uninhabited from a given module. It mirrors Rust's visibility-sensitive inhabitedness rules closely enough for type checking and pattern/use analysis, while treating opaque or unresolved cases conservatively as inhabited.

## Important APIs/data structures
- `is_ty_uninhabited_from` checks a `Ty` using an inference context, target module, and parameter environment.
- `is_enum_variant_uninhabited_from` checks one enum variant after applying generic arguments.
- `UninhabitedFrom` is a `TypeVisitor` that carries target visibility, recursion guards, max traversal depth, `InferCtxt`, and `ParamEnv`.
- `BREAK_VISIBLY_UNINHABITED` and `CONTINUE_OPAQUELY_INHABITED` encode the visitor result using `ControlFlow`.

## Control flow
The public functions create `UninhabitedFrom` and visit either a type or a variant. `visit_ty` prevents infinite recursion with a visited-type set and depth cap, structurally normalizes aliases through an `ObligationCtxt`, then handles ADTs, `!`, tuples, and arrays specially. Structs and enum variants are uninhabited when a visible field is uninhabited; enums are uninhabited when all variants are uninhabited. Arrays are uninhabited only when their length evaluates to a positive value and the element type is uninhabited.

## Dependencies
The logic depends on `hir_def` ADT, variant, field, module, and visibility APIs; `consteval::try_const_usize` for array lengths; `HirDatabase` for field/type data; and `next_solver` for `Ty`, `TyKind`, `GenericArgs`, `EarlyBinder`, `ParamEnv`, `InferCtxt`, and structural normalization.

## Integration points
The functions are crate-private helpers used by type inference and exhaustiveness-like logic to reason about impossible values. They integrate with visibility via `Visibility::is_visible_from`, with lowered field types through `db.field_types`, and with solver normalization so aliases can reveal uninhabited structure when possible.

## Risks
The file notes that both public checks should become queries because they can be slow. Alias normalization failures are treated as inhabited, which is conservative but can miss impossible cases. Recursive types and depth exhaustion are treated as inhabited to match rustc behavior and avoid stack overflow. Visibility means private uninhabited fields are intentionally ignored from outside the defining module.

## Test/build signals
There are no local tests. Signals come from any inference or pattern tests that call inhabitedness-sensitive paths, plus build-time compatibility with `hir_def` visibility/field APIs and next-solver normalization APIs.
