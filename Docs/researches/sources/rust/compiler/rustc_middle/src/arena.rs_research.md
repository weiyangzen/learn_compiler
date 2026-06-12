# Research: sources/rust/compiler/rustc_middle/src/arena.rs

## Purpose

This file declares the arena-allocated type inventory for `rustc_middle`. The `arena_types!` macro lists data structures that can be allocated in the compiler arena associated with `TyCtxt<'tcx>`, including MIR bodies, type checking results, trait-query outputs, metadata-decoded values, HIR owner nodes, coroutine layouts, and query support data.

It centralizes allocation policy: if a middle-layer type needs arena lifetime storage, or needs decoding support into arena references, it is registered here.

## Important APIs and Data Structures

- `arena_types!($macro)`: exported macro that forwards a structured list of arena entries to another macro.
- `arena_types!(rustc_arena::declare_arena)`: invokes the rustc arena declaration machinery to generate the concrete arena support.
- `[decode]` marker: indicates entries for which decoder implementations for `&T` and `&[T]` should be generated.

Listed types cover several domains:

- MIR and promoted MIR: `mir`, `steal_mir`, `promoted`, `steal_promoted`.
- Type and trait results: `typeck_results`, canonical query responses, `impl_source`, specialization graph data.
- HIR/metadata decoded values: `attribute`, `asm_template`, `token_stream`, `hir_owner_nodes`.
- Incremental and dep graph support: `mir_keys`, `dep_kind_vtable`.
- Resolver and crate-level state: `resolver`, `crate_for_resolver`, `resolutions`, `features`.

## Control Flow

At macro expansion time, `arena_types!` passes the list to `rustc_arena::declare_arena`, which generates arena fields and allocation methods. Runtime allocation then occurs through generated arena APIs on `tcx.arena` or related structures. Types marked `[decode]` participate in metadata or on-disk cache decoding into arena-owned references.

## Dependencies

The file references many compiler crates by fully qualified paths: `rustc_middle`, `rustc_hir`, `rustc_ast`, `rustc_index`, `rustc_data_structures`, `rustc_target`, `rustc_abi`, `rustc_feature`, and others. It depends on `rustc_arena` for the macro that consumes the declaration list.

## Integration Points

This is an integration hub between `rustc_middle` data definitions, the arena allocator, and decoder support. Query providers that return arena-backed values rely on these declarations. The on-disk incremental cache and metadata decoder rely on `[decode]` entries for values that are reconstructed with `'tcx` lifetimes.

## Risks

Missing an arena declaration can force unsuitable allocation patterns or prevent decoding of a type that must live for `'tcx`. Adding `[decode]` where not supported can create trait-bound or lifetime errors. The list deliberately duplicates some HIR arena items, such as inline asm template pieces, because both HIR lowering and decoded MIR need allocation; removing such duplication can break metadata decoding.

## Test and Build Signals

The strongest signal is compiler build success after macro expansion. Query decoding tests, incremental compilation tests, and metadata round-trip scenarios cover the `[decode]` paths. Allocation-related regressions often surface as lifetime errors at compile time or as missing generated arena methods.
