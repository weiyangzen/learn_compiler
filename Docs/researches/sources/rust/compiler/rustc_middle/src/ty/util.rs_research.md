# Research: sources/rust/compiler/rustc_middle/src/ty/util.rs

## Purpose
This file collects miscellaneous type-system utilities that are central enough for `rustc_middle::ty` but not large enough for dedicated modules. It covers discriminants, type IDs, structural tails, drop analysis shortcuts, alias expansion, primitive sizing, trait-property fast paths, and provider wiring.

## Important APIs/data structures
`Discr<'tcx>` stores a discriminant bit value and type, with wrapping arithmetic. `CheckRegions` and `NotUniqueParam` support generic-argument shape validation. The `IntTypeExt` extension maps ABI integer types to rustc types and discriminant increments. `OpaqueTypeExpander` and `FreeAliasTypeExpander` implement folding-based expansion. Public functions include `needs_drop_components`, `needs_drop_components_with_async`, `fold_list`, `try_fold_list`, `reveal_opaque_types_in_bounds`, `is_doc_notable_trait`, and `intrinsic_raw`.

## Control flow
Most methods are `TyCtxt` or `Ty` extensions. Tail computation iteratively follows the last field of structs or tuples with a recursion limit. Destructor lookup scans local trait impls for `Drop` or `AsyncDrop`, validates candidates, and records delayed bugs for malformed impl shape. Drop-related methods first decompose obvious components and only call expensive queries when needed. Alias expansion folds only opaque or free alias nodes and uses recursion detection or depth limits.

## Dependencies
The file depends on ABI sizes, apfloat constants, stable hashing, HIR def kinds/attributes, recursion limits, MIR constants, query providers, trait obligations, type folding/visiting, and lang-item-driven trait queries.

## Integration points
Codegen uses struct-tail and metadata decisions. MIR and borrowck depend on `needs_drop`, significant-drop checks, static pointer type construction, and closure environment types. Diagnostics use item descriptions and article helpers. Intrinsic recognition and doc visibility are exposed through query providers.

## Risks
Many helpers are intentionally approximate outside inference contexts, especially region-erased trait checks and drop queries. Normalization is sometimes skipped or best-effort, so callers must satisfy documented preconditions. Recursion limits in tail and alias expansion avoid overflows but may produce error types or delayed bugs.

## Test/build signals
Relevant signals include drop check tests, async drop, unsized tail coercions, pointer metadata, `TypeId`, static/thread-local MIR, closure call ABI, free/opaque alias recursion, intrinsic feature gates, documentation attribute queries, and recursion-limit UI tests.
