# Research: sources/rust/compiler/rustc_const_eval/src/interpret/stack.rs

## Purpose

`stack.rs` manages interpreter stack frames, frame-local variables, storage liveness, local backing allocations, variadic argument storage, tracing spans, and stacktrace frame information. It is the low-level frame lifecycle layer; argument passing and return-value mechanics are mostly handled by call-related modules.

The file defines how locals are represented as dead, immediate, or indirect memory-backed values and when stack allocations are created or destroyed.

## Important APIs/Data Structures

- `Frame<'tcx, Prov, Extra>` stores MIR body, current instance, machine frame extra state, return continuation/place, locals, variadic argument allocations, tracing span guard, and current MIR location or span.
- `ReturnContinuation` is either `Goto { ret, unwind }` for normal frames or `Stop { cleanup }` for the root frame.
- `LocalState<'tcx, Prov>` stores `LocalValue` plus a cached `TyAndLayout`.
- Private `LocalValue<Prov>` is `Dead` or `Live(Operand<Prov>)`.
- `FrameInfo<'tcx>` summarizes stacktrace frames and converts to diagnostic notes.
- Frame lifecycle APIs include `push_stack_frame_raw`, `push_stack_frame_done`, `pop_stack_frame_raw`, and `cleanup_stack_frame`.
- Local lifecycle APIs include `storage_live_dyn`, `storage_live`, `storage_dead`, `deallocate_local`, and `layout_of_local`.
- Vararg APIs include `allocate_varargs` and `deallocate_varargs`.

## Control Flow

`push_stack_frame_raw` creates a frame with all locals dead, initializes machine frame extra state through `Machine::init_frame`, pushes the frame, evaluates required constants for post-monomorphization checking, calls `Machine::after_stack_push`, and enters a tracing span for the frame.

`push_stack_frame_done` marks the return place live, marks locals that have no explicit storage annotations live using `always_storage_live_locals`, and sets the current location to `mir::Location::START`.

`storage_live_dyn` makes a local live. It uses a hot-path heuristic to avoid layout computation for trivially sized types. Unsized locals with metadata allocate stack memory immediately; sized locals become `Immediate::Uninit` and notify `Machine::after_local_write`. If the local was already live, its old backing allocation is deallocated.

`storage_dead` marks a local dead and deallocates any indirect stack allocation. `deallocate_local` only frees `Operand::Indirect` locals and requires `MemoryKind::Stack`.

Frame popping is split. `pop_stack_frame_raw` calls `Machine::before_stack_pop` and removes the frame. `cleanup_stack_frame` deallocates locals and varargs when cleanup is requested, calls `Machine::after_stack_pop`, and returns the machine-selected `ReturnAction`.

Varargs are copied into fresh stack allocations by `allocate_varargs` after checking caller/callee ABI compatibility; `deallocate_varargs` frees those allocations when the frame is cleaned up.

## Dependencies

- Depends on `memory.rs` for stack allocation/deallocation and `MemoryKind::Stack`.
- Depends on `operand.rs` and `place.rs` for local values represented as `Operand`, `Immediate`, `MemPlace`, `MemPlaceMeta`, and `MPlaceTy`.
- Depends on `Machine` hooks for frame initialization, stack push/pop, local writes, and return actions.
- Uses MIR bodies, local declarations, locations, source scopes, and dataflow `always_storage_live_locals`.
- Diagnostic integration depends on `errors::FrameNote` and rustc span/def-path APIs.

## Integration Points

- `step.rs` advances `Frame.loc`, calls storage live/dead statements, and pops/returns frames through call/return helpers.
- `operand.rs` reads locals through `local_at_frame_to_op`; `place.rs` writes locals and may move them to memory.
- Memory leak checks and stack cleanup depend on stack locals using `MemoryKind::Stack`.
- Tracing spans provide per-frame context for interpreter tracing and Miri chrome traces.
- `FrameInfo::generate_stacktrace_from_stack` feeds interpreter diagnostics and handles MIR-inlined source scopes.

## Risks

- `Place::Local` uses `locals_addr` as a sanity check; stale places across frame changes can otherwise target the wrong local storage.
- The hot-path liveness heuristic delays layout computation for large sized locals, so some size errors are detected on first initialization rather than at storage-live time.
- Cleanup can be skipped for root frames with `Stop { cleanup: false }`; code that expects normal deallocation hooks must account for this.
- Vararg allocations are separate stack allocations and must be deallocated even though the va-list pointer map lives in `memory.rs`.
- `SpanGuard` must not become `Send`; dropping it on another thread would corrupt tracing span enter/exit balance.

## Test/Build Signals

- Stack tests should cover frame push/pop, root frame cleanup modes, storage live/dead, dead-local UB, optimized immediate locals, indirect locals, unsized locals with metadata, varargs allocation/deallocation, and stacktraces with inlined scopes.
- Machine integration tests should verify `init_frame`, `after_stack_push`, `before_stack_pop`, `after_stack_pop`, and `after_local_write` hook ordering.
- Debug assertions detect invalid root-frame push state, return-place death, unexpected unsized immediates, and locals buffer mismatches.
