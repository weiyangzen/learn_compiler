# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver.rs

## Purpose

This file is the root module for rust-analyzer's integration with the next trait solver type system. It declares solver submodules, re-exports the central IR types, defines common rustc-type-ir aliases specialized to `DbInterner`, and constructs shared default types, consts, regions, and empty interned slices.

## Important APIs/Data Structures

- Module declarations cover ABI, allocation, binders, consts, def ids, folding, fulfillment, generic args, generics, inference, interner, normalization, obligations, predicates, regions, solver, types, and utilities.
- Public re-exports expose the local solver IR to the rest of `hir-ty`.
- Type aliases include `Binder`, `EarlyBinder`, `Canonical`, `GenericArgs`-adjacent aliases, `FnSig`, `PolyFnSig`, `TypingMode`, `TypeError`, and `QueryResult`.
- `DefaultTypes`, `DefaultConsts`, `DefaultRegions`, `DefaultEmpty`, and `DefaultAny` group reusable interned defaults.
- `default_types(db)` initializes a process-global `OnceLock<DefaultAny<'static>>`.

## Control Flow

`default_types` creates a `DbInterner` without a crate and initializes the global defaults on first use. It interns primitive scalar types, `unit`, `bool`, `char`, `str`, `never`, error types, common references/slices/pointers, default consts including all `u8` values, common regions, empty interned slices, and small predefined variance/bound-var lists. Interned values are stored with `ManuallyDrop` so their references remain valid for process lifetime and can be viewed under any database lifetime.

## Dependencies

- Depends on many sibling modules for concrete type, const, region, predicate, generic arg, allocation, and interner definitions.
- Uses `rustc_type_ir` aliases and traits specialized to `DbInterner`.
- Uses `HirDatabase` only to build an interner and access language/target context for defaults.
- Uses `OnceLock` and intentional lifetime transmutation patterns described in the module comment.

## Integration Points

- Most `hir-ty` code imports solver-facing types through this root module.
- MIR lowering uses `default_types` for common primitive and error types.
- Const evaluation, monomorphization, trait solving, inference, and display code rely on the re-exported aliases and interned defaults.
- The root module defines the public surface that hides many internal submodules while keeping selected APIs available.

## Risks

- The module relies on advisory lifetimes and interned data transmutation. The design is intended to be memory-safe because values are immutable and interned, but misuse would be difficult to audit locally.
- `default_types` is process-global and crate-agnostic; defaults must not accidentally capture crate-specific state.
- Adding new default values requires ensuring they are permanently interned and safe to expose under arbitrary `'db` lifetimes.
- Re-export changes can have wide compile-time impact across `hir-ty`.

## Test/Build Signals

- Build failures in many solver users quickly reveal broken aliases or re-exports.
- Runtime panics around default values usually indicate incorrect initialization or missing interned defaults.
- MIR lowering and solver tests indirectly validate the default type/const/region sets.
