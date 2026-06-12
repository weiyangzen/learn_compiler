# Research: sources/rust/compiler/rustc_query_impl/src/lib.rs

## Purpose

`lib.rs` is the crate root for `rustc_query_impl`. It enables required unstable features, declares query implementation modules, re-exports query-system integration helpers, defines the per-query vtable lookup trait, builds `QuerySystem`, and installs hooks into `rustc_middle::util::Providers`.

## Important APIs and Data Structures

- Public re-exports: `make_dep_kind_vtables`, `CollectActiveJobsKind`, `collect_active_query_jobs`, `QueryJobMap`, `break_query_cycle`, and `print_query_stack`.
- `GetQueryVTable<'tcx>` is implemented by generated marker types in `query_impl.rs`.
- `query_system()` constructs a `QuerySystem` with arenas, vtables, providers, optional disk cache, job counter, and cycle-handler nesting lock.
- `provide()` installs hooks for self-profile string allocation, query key hash verification, and query-value encoding.

## Control Flow

The crate root wires together macro-generated query vtables with provider sets supplied by the compiler driver. `query_system()` receives local and external providers plus the optional on-disk cache and returns the initialized query runtime. Later, `provide()` registers this crate's maintenance hooks so the broader compiler can call into profiling and incremental serialization support.

## Dependencies

It depends on `rustc_middle` query, provider, dep-graph, and on-disk-cache types; `rustc_data_structures` synchronization primitives; and local modules `dep_kind_vtables`, `execution`, `job`, `plumbing`, `profiling_support`, and `query_impl`.

## Integration Points

The compiler session uses `query_system()` to attach a query engine to `TyCtxt`. Other crates consume the public re-exports for dep-kind vtables, deadlock recovery, and panic query-stack reporting. Hook installation connects `rustc_middle` provider plumbing to this crate's profiling and incremental-cache code.

## Risks

The job counter starts at `1` because `QueryJobId` wraps `NonZero`; changing initialization can break ID construction. The `incremental` flag controls which generated execution function each vtable stores. Missing a hook in `provide()` would disable verification, serialization, or profiling finalization without touching query execution itself.

## Test and Build Signals

Signals include successful compiler linking with generated query modules, bootstrap checks for query system initialization, incremental cache encode/verify hooks running, and self-profile output receiving query mappings.
