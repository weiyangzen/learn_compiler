# Research: sources/rust/compiler/rustc_public/src/compiler_interface.rs

## Purpose
This module is the central bridge-facing implementation behind `rustc_public` APIs. It maps public stable handles to rustc internal values, delegates queries to `rustc_public_bridge::context::CompilerCtxt`, converts results back through `Stable`, and stores all per-run state in a scoped TLS-backed `CompilerInterface`.

## Important APIs/data structures
`BridgeTys` implements `rustc_public_bridge::Bridge` by associating bridge type families with `rustc_public` handle/data types. `CompilerInterface` owns `RefCell<Tables<'tcx, BridgeTys>>` and `RefCell<CompilerCtxt<'tcx, BridgeTys>>`. Methods cover crate discovery, item/MIR retrieval, traits/impls/foreign items, generics/predicates, attributes/spans, ADTs, functions, constants, type construction and inspection, monomorphized instances, allocations, target info, ABI/layout, MIR pretty helpers, operators, associated items, and vtable entries. `run` and `with` manage scoped TLS access.

## Control flow
Each query borrows tables and compiler context, converts stable IDs into internal IDs via tables or `RustcInternal`, calls a bridge context method, and stabilizes the result. `run` rejects nested execution, stores a raw pointer to the interface in scoped TLS, executes the callback, and clears the scope. `with` asserts TLS is set, recovers the current interface pointer, and dispatches the closure.

## Dependencies
The module depends on `rustc_public_bridge`, rustc HIR def kinds, many public ABI/MIR/type/target modules, `scoped_tls`, `RefCell`, `Cell`, and `tracing`. It also depends on the `unstable::{Stable, RustcInternal}` conversion traits.

## Integration points
Almost every public method in `lib.rs`, `crate_def.rs`, `mir`, `ty`, `target`, and `rustc_internal` eventually calls into `CompilerInterface` through `with`. The bridge tables are the integration point that preserve stable handle identity across conversions inside one run.

## Risks
The raw pointer TLS design is intentionally thread-local and non-nestable; using handles across different `run` invocations can confuse tables. Borrow ordering can panic if a query tries to reborrow incompatible `RefCell`s. Any internal rustc query signature drift requires matching bridge and stable conversion changes.

## Test/build signals
Build failures signal bridge trait mismatch or missing stable conversions. Runtime tests should exercise nested-run rejection, item/body queries, instance resolution, layout/ABI queries, allocation queries, span/attribute conversion, and use of stale handles across runs where applicable.
