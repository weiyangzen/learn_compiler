# Research: sources/rust/compiler/rustc_middle/src/ty/context.rs

## Purpose
This file defines the central type context surface for rustc_middle. It owns the global compiler context shape, type-system interners, common pre-interned values, query feeding helpers, `TyCtxt` construction/entry, and many convenience APIs used throughout the compiler.

## Important APIs/Data Structures
- `CtxtInterners<'tcx>` owns sharded intern sets for types, consts, regions, generic args, clauses, lists, allocations, ADT defs, valtrees, patterns, captures, and solver-related structures.
- `CommonTypes`, `CommonLifetimes`, and `CommonConsts` pre-intern primitive types, common infer/bound variables, `'static`, erased regions, unit/boolean constants, and the ZST valtree.
- `TyCtxt<'tcx>` is the copyable handle that derefs to `GlobalCtxt<'tcx>`.
- `GlobalCtxt<'tcx>` stores arenas, session data, dep graph, query system, caches, interners, target layout, allocation map, common values, hooks, and jobserver state.
- `TyCtxtFeed<'tcx, K>` is a restricted capability for feeding query values for newly-created definitions.
- Macro-generated APIs include direct interners (`intern_region`, `intern_valtree`, `mk_pat`, `mk_const_alloc`, `mk_layout`, `mk_adt_def_from_data`, `mk_external_constraints`) and slice interners (`mk_args`, `mk_type_list`, `mk_const_list`, `mk_clauses`, and related list constructors).

## Control Flow
Global context creation parses target layout, initializes interners, builds common pre-interned values, constructs `GlobalCtxt`, and enters it via `GlobalCtxt::enter`. Entering creates an `ImplicitCtxt`, installs the current global context pointer, and runs the closure through TLS. Interning generally checks a sharded set for an equivalent value, allocates into the arena on miss, and returns an interned wrapper. Cached type info is computed during type and const interning. Definition creation goes through `TyCtxt::create_def`/`TyCtxtAt::create_def`, mutates definitions in the incremental engine, then returns `TyCtxtFeed` so required query values can be installed.

## Dependencies
This file is a hub for rustc_middle and imports session, query, HIR, MIR, trait solver, dep graph, metadata, target layout, lint, diagnostic, arena, stable hashing, and rustc_type_ir components. It directly ties the type layer to `rustc_hir`, `rustc_span`, `rustc_query_system`, `rustc_data_structures`, `rustc_middle::mir`, and trait solving caches.

## Integration Points
Almost every other file in this work item uses `TyCtxt` APIs from here. `consts/valtree.rs` uses the valtree and const list interners; `generic_args.rs` uses `mk_args` and parameter construction; `generics.rs` queries `generics_of`; `fold.rs` uses `TyCtxt` as the folder interner; `erase_regions.rs` registers a provider and calls `erase_and_anonymize_regions_ty`; `tls.rs` installs the implicit context created here; `impl_interner.rs` implements the `rustc_type_ir::Interner` trait for this `TyCtxt`.

## Risks
Interning invariants are central: equality, hashing, and `Borrow` implementations must agree or structurally identical compiler values may not canonicalize. `TyCtxtFeed` is deliberately restricted because feeding query values at the wrong time can break incremental compilation. Global context entry relies on TLS and a current-gcx pointer with lifetime invariants enforced by locks and closure scoping. Changes to common pre-interned value counts or layouts can affect performance broadly. `check_args_compatible` includes special handling for inherent associated types and type consts, so generic argument changes can produce subtle ICEs.

## Test/Build Signals
Primary signals are full rustc builds, query-system tests, incremental compilation tests, trait solver suites, and UI tests that exercise generic argument validation, diagnostics, lint emission, target-feature calls, and metadata. Performance runs are also important because interner sizing and hot-path list construction are tuned for compiler throughput.
