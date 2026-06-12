# Research: sources/rust/compiler/rustc_middle/src/ty/generic_args.rs

## Purpose

This file defines `GenericArg<'tcx>` and `GenericArgs<'tcx>`, the compact representation for type, lifetime, and const arguments in the Rust type system. It packs an interned `Ty`, `Region`, or `Const` pointer with low-bit tags, provides accessors and conversions, builds argument lists for items and compiler-generated closures/coroutines, and implements folding, visiting, encoding, decoding, and lifting.

## Important APIs and Data Structures

- `GenericArgKind<'tcx>` and `TermKind<'tcx>` alias the type-ir generic argument and term kinds for `TyCtxt`.
- `GenericArg<'tcx>` stores a tagged `NonNull<()>` pointer plus a marker tying it to `Ty`, `Region`, and `Const` lifetimes.
- Tag constants `TYPE_TAG`, `REGION_TAG`, `CONST_TAG`, and `TAG_MASK` encode the argument kind in low pointer bits.
- `GenericArgKind::pack` constructs a tagged `GenericArg`.
- `GenericArg::kind`, `as_region`, `as_type`, `as_const`, `as_term`, `expect_region`, `expect_ty`, and `expect_const` unpack values.
- `GenericArgs<'tcx> = List<GenericArg<'tcx>>`; `GenericArgsRef<'tcx> = &'tcx GenericArgs<'tcx>`.
- `GenericArgs::identity_for_item`, `for_item`, `extend_to`, `fill_item`, `fill_single`, and `extend_with_error` build full argument lists from generics.
- `GenericArgs::as_closure`, `as_coroutine_closure`, `as_coroutine`, and `as_inline_const` interpret compiler-generated synthetic argument layouts.
- `UserArgs<'tcx>` and `UserSelfTy<'tcx>` record user-provided fully qualified path arguments and inherent-impl self type constraints.

## Control Flow

Packing checks that interned pointers have enough alignment for low-bit tagging, chooses a tag by kind, casts the pointer to `NonNull<()>`, and sets tag bits. Unpacking clears tag bits, reconstructs the original interned pointer with `Interned::new_unchecked`, then returns the corresponding `GenericArgKind`.

Argument-list construction walks parent generics first and then own generics so each parameter index matches the current argument length. The closure passed to `for_item` or `extend_to` can inspect earlier args, which is important when default parameters depend on previous parameters.

Closure and coroutine splitting rely on fixed synthetic layouts at the end of the args list. They pattern-match the slice tail and `expect_ty` for synthetic type slots.

Folding and visiting dispatch through the unpacked kind. `GenericArgsRef` folding has hot-path specializations for lengths 0, 1, and 2, reusing the original interned list when elements do not change. Type-list folding has a similar special case for length 2.

## Dependencies

The file depends on:

- `rustc_data_structures::intern::Interned`, `rustc_type_ir::WithCachedTypeInfo`, and `TypeWalker`.
- `rustc_errors::IntoDiagArg` for diagnostics.
- `rustc_serialize` plus `TyEncoder`/`TyDecoder` for encoding/decoding.
- `smallvec::SmallVec` for temporary argument construction.
- `crate::ty` for closure/coroutine/inline-const arg wrappers, lists, folding, visiting, lifting, and constructors.

## Integration Points

Generic args are used across item types, trait refs, impl refs, aliases, closures, coroutines, inline consts, and substitutions. `Generics` in `generics.rs` describes formal parameters; this file creates actual argument lists matching those parameters. `context.rs` interns args through `tcx.mk_args` and `mk_args_from_iter`; `context/impl_interner.rs` exposes the same operations to type-ir.

Diagnostics use `IntoDiagArg` and `print_as_list`. Type traversal code uses `GenericArg::walk`, `TypeFoldable`, and `TypeVisitable`.

## Risks

- Low-bit tagging depends on pointer alignment of interned type, region, and const storage. The assertions in `pack` catch violations.
- `expect_*` accessors ICE on kind mismatches; callers must know parameter kind layout.
- Synthetic closure/coroutine arg layouts must stay synchronized with the constructors and type-ir split APIs.
- `fill_single` asserts `param.index == args.len()`, so generics metadata ordering must be exact.
- Folding hot paths must preserve interning and reuse semantics; returning a newly interned list unnecessarily can hurt performance.

## Test and Build Signals

Signals include generic substitution tests, closure and coroutine type tests, const generic tests, encoding/decoding metadata tests, incremental/stable hashing tests, and perf benchmarks involving heavy substitution. Debug ICEs around expected type/region/const or missing synthetic args indicate layout mismatches.
