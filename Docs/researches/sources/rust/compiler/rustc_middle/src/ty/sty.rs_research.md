# Research: sources/rust/compiler/rustc_middle/src/ty/sty.rs

## Purpose
This file re-exports and specializes the core `rustc_type_ir` type representation for `TyCtxt<'tcx>`, then adds constructors and query-facing utilities for `Ty<'tcx>`. It is one of the central bridges between generic type-ir abstractions and rustc_middle's interned type context.

## Important APIs/data structures
Important aliases include `TyKind<'tcx>`, `FnSig<'tcx>`, `Binder<'tcx, T>`, `AliasTy<'tcx>`, placeholder/bound aliases, and `TypingMode`. `Article` supports diagnostics. `CoroutineArgsExt` defines reserved coroutine variants, discriminants, state field types, and prefix types. `UpvarArgs` abstracts closure, coroutine, and coroutine-closure captured upvar tuples. `InlineConstArgs` packages inherited parent args plus the inferred inline-const type. `ParamTy` and `ParamConst` represent generic type and const parameters.

The largest API surface is `impl Ty<'tcx>`, especially `new_*` constructors, `kind`, type predicates (`is_unit`, `is_ref`, `is_box`, `is_numeric`, etc.), metadata helpers, discriminant helpers, closure-kind conversions, sizedness fast paths, and type walking.

## Control flow
Construction usually funnels through private `Ty::new`, which interns a `TyKind` via `tcx.mk_ty_from_kind`. Many constructors select pre-interned primitive or inference types from `tcx.types` before falling back to new interning. Utility methods are mostly pattern matches over `self.kind()`, with debug assertions guarding incorrect `DefKind` or dyn-trait projection counts.

## Dependencies
The file depends on `rustc_type_ir` for the canonical shape of types, HIR `DefKind`, `LangItem`, spans and symbols, ABI indices, and `TyCtxt` services such as lang-item lookup, associated items, coroutine layout, argument validation, and struct-tail analysis.

## Integration points
It is consumed by most compiler phases that inspect or construct types: type checking, trait solving, MIR building, layout, diagnostics, codegen preparation, and coroutine lowering. It also implements `rustc_type_ir::inherent::Ty` and `Tys` so generic type-ir algorithms can construct rustc_middle types.

## Risks
Incorrect constructor invariants can intern malformed types that later ICE in unrelated phases. Coroutine witness region erasure is deliberately subtle to avoid recursive async overflow. `skip_norm_wip` uses are pragmatic but can hide normalization assumptions. Metadata and sizedness helpers intentionally return conservative answers in generic or alias-heavy cases.

## Test/build signals
Build failures often appear broadly because this file is foundational. Useful signals include UI tests for closures, coroutine layout, async drop, dyn trait objects, inline consts, pattern types, SIMD/scalable vectors, pointer metadata, and incremental/type-size assertions under 64-bit builds.
