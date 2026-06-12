# Research: sources/rust/src/tools/miri/src/machine.rs

## Purpose

`machine.rs` defines Miri's global interpreter machine state and implements rustc_const_eval's `Machine` trait. It is the central integration layer that gives the generic interpreter Miri-specific memory kinds, provenance, allocation metadata, stack-frame metadata, intrinsic/foreign dispatch, pointer-int behavior, alignment and validity policy, borrow tracking, data-race detection, scheduling/preemption hooks, diagnostics spans, environment/runtime state, and profiling.

## Important APIs/Data Structures

- Configuration enums: `AlignmentCheck`, `RejectOpWith`, `IsolatedOp`, `BacktraceStyle`, `ValidationMode`, and `FloatRoundingErrorMode`.
- `FrameExtra` stores borrow-tracker frame state, catch-unwind data, measureme timing, user relevance, and data-race frame state.
- `MiriMemoryKind` classifies allocations (`Rust`, `C`, `Machine`, `Global`, `ExternStatic`, `Tls`, `Mmap`, and others) and defines leak permissions.
- `Provenance` is either `Concrete { alloc_id, tag }` or `Wildcard`; `ProvenanceExtra` carries borrow-tag information during memory accesses.
- `AllocExtra` stores per-allocation borrow tracking, data-race state, leak backtrace, and synchronization objects.
- `PrimitiveLayouts` caches common primitive layouts.
- `MiriMachine` holds global state for tcx, borrow/data-race systems, ptr-int tracking, env/args/TLS, fds/dirs/epoll, clocks, threads, blocking I/O, profiler, extern statics, RNG, allocation tracking, alignment policy, scheduling, GC, page/stack constants, allocator shims, and float behavior.
- `MiriInterpCx<'tcx>` aliases `InterpCx<'tcx, MiriMachine<'tcx>>`; `MiriInterpCxExt` supports extension-trait patterns.
- `MachineCallback` and `callback!` define provenance-aware boxed callbacks for asynchronous machine operations.

## Control Flow

`MiriMachine::new` builds machine state from `MiriConfig`: primitive layouts, RNG seed, borrow/data-race mode, page and stack parameters, thread manager, blocking I/O, CPU affinity, profiler, native library handles, allocator state, GC intervals, and feature flags. `late_init` finishes setup that needs a full interpreter context: environment variables, extern statics, and thread manager initialization.

The `Machine` implementation supplies interpreter hooks. Function lookup emulates foreign items, intercepts GenMC functions, or loads MIR. Intrinsics delegate to `intrinsics/mod.rs`; dynamic symbols delegate to shims. Allocation hooks initialize `AllocExtra`, record spans and backtraces, convert global allocations to Miri provenance, and handle extern/thread-local statics. Memory read/write/deallocation hooks run data-race checks, GenMC events, borrow-tracker checks, sync-object access rules, allocation tracking diagnostics, and deallocation bookkeeping. Stack hooks initialize frame extras, update user-relevant frame caches, handle borrow-tracker stack pop, profiling, unwinding, and data-race local tracking.

Before each terminator, the machine increments execution counters, optionally reports progress, runs provenance GC, may preempt the active thread, and advances the monotonic clock. Pointer hooks implement wildcard provenance and exposed-provenance behavior via allocation-address tracking. Float hooks delegate NaN generation and non-deterministic rounding behavior.

## Dependencies

This file depends on rustc interpreter traits and types, rustc layouts, MIR, target features, allocator shim generation, target OS/arch metadata, measureme, rand, libloading under feature guards, and most Miri modules: allocation bytes/addressing, borrow trackers, clocks, concurrency/data-race/GenMC, diagnostics, eval config, helpers, intrinsics, math, provenance GC, shims, TLS, and unwind/panic support.

## Integration Points

`lib.rs` re-exports the machine's types and aliases. `eval.rs` creates `MiriMachine` and `MiriInterpCx`. All extension traits operate on `MiriInterpCx`. Shims use machine state for fds, env vars, extern statics, TLS, clocks, isolation, and native libraries. Concurrency modules integrate through thread and data-race hooks. Borrow trackers integrate through provenance, retagging, frame/allocation state, and memory hooks. Provenance GC uses `VisitProvenance` implementations here.

## Risks

The file is a high-blast-radius integration point. Invariants must stay aligned across global and allocation data-race variants, provenance tags, allocation kinds, leak permissions, and machine memory maps. Wildcard provenance intentionally over-approximates exposed pointer behavior and can accept some invalid code. Native-library loading can introduce host undefined behavior if misused. Symbolic alignment depends on side tables for all relevant allocation IDs. Stack/frame relevance and allocation spans affect diagnostic quality. The `VisitProvenance` implementation must be updated whenever new machine fields store pointers, allocation IDs, or borrow tags, or GC can remove live state.

## Test/Build Signals

Signals include successful Miri crate build against rustc internals, UI tests for alignment/validity, borrow tracking, Tree/Stacked Borrows, data-race detection, GenMC mode, thread scheduling, panic/unwind, extern statics, TLS, allocation/leak diagnostics, pointer-int casts, native-library feature builds, and float non-determinism. Debug builds stress provenance GC more frequently, making them useful for finding missing `VisitProvenance` edges.
