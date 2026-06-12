# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/machine.rs

## Purpose
This file defines the real CTFE interpreter machine. It provides compile-time semantics for function calls, intrinsics, memory/global access, pointer provenance, retagging, recursion/step limits, and final validation support.

## Important APIs/Data Structures
- `CompileTimeMachine<'tcx>` stores evaluated step count, CTFE stack, mutable-global access policy, alignment policy, static root tracking, union data-range cache, and current `RetagMode`.
- `CheckAlignment` selects no alignment checks or hard errors.
- `CanAccessMutGlobal` gates reads from mutable globals.
- `MemoryKind::Heap { was_made_global }` models CTFE heap allocations and whether `const_make_global` allowed them to leak into final values.
- `CompileTimeInterpCx` aliases `InterpCx<CompileTimeMachine>`.
- Helper methods include `hook_special_const_fn`, `guaranteed_cmp`, `best_lint_scope`, and `location_triple_for_span`.
- The `Machine` implementation supplies CTFE-specific implementations for MIR loading, calls, intrinsics, panics, assertions, runtime checks, global/memory hooks, retagging, stack storage, and union cache.

## Control Flow
Machine construction records policy knobs for the evaluation. Calls pass through `hook_special_const_fn`, which intercepts panic lang items and redirects `panic_fmt` to `const_panic_fmt`; non-const item calls are rejected before MIR loading. Intrinsic dispatch first delegates to shared interpreter intrinsics, then handles CTFE-specific cases such as `ptr_guaranteed_cmp`, `const_allocate`, `const_deallocate`, `const_make_global`, validity assertions, `type_id_vtable`, `type_of`, `size_of_type_id`, and `field_offset`; unsupported must-override intrinsics error, while others may fall back to an item body. Each terminator increments a counter and emits the long-running const-eval lint/warnings at thresholds. Memory hooks reject writes to globals, reject reads from mutable globals when policy says no, detect recursive static initialization, and reject nonzero writes through immutable provenance.

## Dependencies
The file depends on the generic interpreter `Machine` contract, MIR/typing/layout APIs, `FnAbi`, allocation/provenance types, lang items and symbols, const-eval diagnostics, `LongRunning` diagnostics, dynamic trait/type-info helpers, and validity requirement queries.

## Integration Points
`eval_queries.rs` instantiates this machine for all real CTFE queries. `dyn_trait.rs` and `type_info.rs` extend `InterpCx<CompileTimeMachine>` with type-info writers used by intrinsics. `error.rs` consumes the machine stack for diagnostics. `interpret/call.rs` invokes the `Machine` call hooks and retag mode hooks.

## Risks
This file holds several soundness boundaries: mutable global reads in constants, writes through immutable/shared provenance, recursive static initialization, pointer comparison knowledge, exposed provenance, final heap leakage, and retag behavior. Intrinsic support is tightly coupled to core/lang item symbols. Long-running lint behavior affects termination of infinite const eval. The union cache is enabled only with extra UB checks, so validation behavior can vary by option.

## Test/Build Signals
High-value signals include CTFE UI tests for panics, asserts, mutable/static access, recursive statics, const heap allocation APIs, pointer comparison, long-running const eval linting, type reflection intrinsics, field offsets, target-feature calls, and `-Z extra-const-ub-checks`. Build failures usually indicate `Machine` trait drift or lang item/symbol layout changes.
