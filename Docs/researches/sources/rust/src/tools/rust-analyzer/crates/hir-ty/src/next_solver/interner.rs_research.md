# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/interner.rs

## Purpose

This file implements the rust-analyzer next-solver interner. It maps rust-analyzer database IDs and interned values into the `rustc_type_ir::Interner` interface, provides interned slice/value helpers, bridges solver queries to `HirDatabase`, manages thread-local database/cache state, and supports GC marking for interned type data.

## Important APIs and Data Structures

- `DbInterner<'db>` stores `db`, optional active crate, and optional lang items. Constructors include `conjure`, `new_no_crate`, and `new_with`.
- Interning macros `interned_slice`, `impl_stored_interned_slice`, `impl_foldable_for_interned_slice`, and `impl_stored_interned` generate lightweight interned wrapper types and stored query-safe variants.
- `WorldExposer` abstracts visiting interned values/slices for GC.
- `AdtDef` and `AdtFlags` wrap ADT identity and cached structural flags such as fundamental, packed, box, phantom data, and manually-drop.
- `Pattern<'db>`, `PatternKind<'db>`, and `PatList<'db>` implement interned pattern values with flags, folding, visiting, and relation support.
- The `Interner for DbInterner<'db>` impl defines all associated solver types and query methods.
- `tls_db` and `tls_cache` provide attached database access and per-revision global solver cache.

## Control Flow

Construction with `new_with` reinitializes the solver cache and loads crate lang items; `new_no_crate` is limited to interning-only use. The `Interner` impl forwards metadata queries to rust-analyzer sources: generics, variances, item types, signatures, predicates, impl trait refs, trait flags, lang items, opaque hidden types, coroutine data, and impl lookup. Impl lookup simplifies the self type, enumerates relevant impls by crate/block/trait/type, handles int/float inference variables specially, then appends blanket impls.

Interned slices and patterns use unsafe lifetime transmutation to store canonical `'static` interned data while exposing `'db` typed views. Bound variable helpers replace or shift escaping bound variables through `BoundVarReplacer`. Thread-local DB attachment enforces stable attached DB identity unless explicitly allowed to change. GC collection registers all relevant interned storages, then marks reachable interned values through `GenericTypeVisitable`.

## Dependencies

The file depends on many rust-analyzer crates (`base_db`, `hir_def`, `HirDatabase`, signatures, lang items, expression stores, method resolution, opaques, builtin derive, dyn compatibility, specialization) and `rustc_type_ir` interner/query traits. It also depends on local next-solver modules for types, constants, predicates, regions, generics, folders, ABI safety, and utility functions.

## Integration Points

Nearly every next-solver type operation goes through `DbInterner`: type construction, relation, folding, solver evaluation, impl lookup, lang-item recognition, printing, and global cache access. `ir_print.rs` relies on attached DB access. The solver context uses `evaluate_root_goal_for_proof_tree_raw` through this interner. Garbage collection depends on every interned next-solver storage being registered here.

## Risks

The file uses several unsafe transmutations and has explicit FIXME comments around `Send`/`Sync`, field type behavior, coroutine hidden types, const conditions, alias variances, and argument compatibility. Missing a storage in `collect_ty_garbage` can free live interned data. Using `new_no_crate` where trait solving requires a crate will panic. Thread-local DB and cache validity rely on nonce/revision checks and disciplined attachment.

## Test and Build Signals

Signals include successful trait solving with crate lang items, correct relevant impl enumeration for concrete and numeric inference self types, stable cache invalidation across database revisions, pattern folding/relation behavior, correct ADT flag extraction, proof-tree evaluation through the interner, and safe GC runs when no unrecorded type values remain.
