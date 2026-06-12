# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/generic_arg.rs

## Purpose
This file implements next-solver generic arguments, generic argument lists, and terms. It adapts rust-analyzer interned `Ty`, `Const`, and `Region` values to rustc's generic-argument traits while using pointer tagging to keep `GenericArg` and `Term` compact.

## Important APIs and Data Structures
- `GenericArgImpl` is the tagged pointer representation shared by `GenericArg` and `Term`.
- `GenericArg` can hold a type, const, or lifetime; `Term` can hold only a type or const.
- `StoredGenericArg` and `StoredGenericArgs` provide owned, refcounted storage for longer-lived generic arguments.
- `GenericArgs` is an interned slice with constructors such as `for_item`, `for_item_with_defaults`, `fill_rest`, `fill_with_defaults`, and `error_for_item`.
- `mk_param` and `error_for_param_kind` create identity or error arguments for `GenericParamId`.
- `TermVid` groups type and const inference variable ids.

## Control Flow
Construction tags interned pointers with low bits for type, const, or region and later decodes them in `kind` or `term_kind`. `StoredGenericArg::new` increments the underlying interned refcount by cloning and forgetting the clone, while `Drop` decrements the matching refcount. `GenericArgs::for_item` reads `Generics`, builds arguments with a small `ArrayVec` fast path for up to ten parameters, and falls back to `Vec` for larger items. Default-aware constructors instantiate defaults using previously built arguments.

## Dependencies
The file depends on `rustc_type_ir` generic argument, term, relate, visiting, and closure/coroutine argument traits; `arrayvec`; `intern::InternedRef`; `hir_def::GenericParamId`; local interning macros; and next-solver `Ty`, `Const`, `Region`, `Generics`, and `DbInterner`.

## Integration Points
Generic argument handling is foundational for ADTs, traits, impls, closures, coroutines, canonicalization, relation, and solver queries. `DbInterner::mk_args` and `mk_args_from_iter` provide the interner-facing collection hooks expected by rustc type IR.

## Risks
Pointer tagging is unsafe by design and assumes interned pointers have sufficient alignment and correct lifetime/refcount handling. Calling `Term::kind` on a region-tagged value is unreachable and must remain impossible through module encapsulation. `type_at`, `region_at`, and `const_at` use `DbInterner::conjure()` for fallback errors, so invalid indexes may produce broad error values rather than precise failures. Split methods for closure and coroutine args panic if called on the wrong argument shape.

## Test and Build Signals
Build failures will catch rustc trait API drift. Runtime signals include generic default instantiation, identity args for items, closure/coroutine argument splitting, stored generic arg refcount stability, and relation/folding behavior across type, const, and lifetime arguments.
