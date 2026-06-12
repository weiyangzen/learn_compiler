# Research: sources/rust/compiler/rustc_const_eval/src/interpret/eval_context.rs

## Purpose

This file defines the interpreter context `InterpCx` and core context-level services used while executing MIR. It connects rustc type/layout queries, the active abstract machine, memory, stack frames, typing environment, control-flow position, constant/global evaluation, dynamic layout queries, and diagnostic utilities.

## Important APIs/data structures

- `InterpCx<'tcx, M>` stores the `machine`, `TyCtxtAt`, post-analysis `typing_env`, `Memory`, and cached recursion limit.
- Trait impls for `HasDataLayout`, `HasTyCtxt`, `HasTypingEnv`, `LayoutOfHelpers`, and `FnAbiOfHelpers` adapt `InterpCx` to rustc layout and ABI query infrastructure.
- `layout_of`, `fn_abi_of_fn_ptr`, and `fn_abi_of_instance_no_deduced_attrs` wrap query helpers with machine-controlled tracing spans.
- `mir_assign_valid_types` and `from_known_layout` validate layout compatibility, especially in debug builds.
- `new`, `cur_span`, `stack`, `frame`, `body`, and related frame accessors expose execution state.
- `load_mir`, `resolve`, and `instantiate_from_*_normalize_erasing_regions` bridge MIR bodies and generic instances into the interpreter environment.
- `size_and_align_from_meta` and `size_and_align_of_val` compute dynamic size/alignment for DSTs.
- `go_to_block`, `return_to_block`, and `unwind_to_block` mutate control-flow state.
- `eval_global`, `eval_mir_constant`, `ctfe_query`, `dump_place`, `generate_stacktrace`, and `adjust_nan` provide higher-level evaluation and debugging services.

## Control flow

Construction in `new` asserts that const evaluation runs in `TypingMode::PostAnalysis`, then initializes memory and records the root span. Layout and ABI requests flow through the helper trait impls, which normalize rustc query errors into interpreter errors. MIR loading chooses promoted MIR when requested, otherwise delegates to `Machine::load_mir`, and rejects bodies tainted by earlier type errors.

During execution, frame helpers delegate stack storage to the `Machine` trait. Generic MIR data is instantiated through the current or specified frame's `Instance`, while function resolution uses `ty::Instance::try_resolve` and converts unresolved cases into `TooGeneric`. Dynamic layout computation recurses through structs/tuples with unsized tail fields, reads vtable size/alignment for trait objects, uses metadata length for slices/strings, and returns `None` for extern types with unknown layout. Control-flow helpers write the current frame location for normal jumps, returns, cleanup unwinds, continuing unwinds, or termination hooks.

## Dependencies

- rustc middle type, MIR, layout, ABI, and query APIs.
- `Machine` hooks for stack access, MIR loading, unwind termination, tracing, and float NaN policy.
- Interpreter memory/place abstractions from sibling modules.
- Error plumbing through `InterpErrorKind`, `ErrorHandled`, UB/invalid helpers, and rustc diagnostics.
- `either::{Left,Right}` is used to represent active MIR locations versus unwind propagation locations.

## Integration points

- Most interpreter modules rely on `InterpCx` for layout, memory, stack, type instantiation, and diagnostics.
- `intrinsics.rs` uses `find_closest_untracked_caller_location`, `size_and_align_of_val`, `return_to_block`, `eval_mir_constant`, and float adjustment.
- `discriminant.rs` relies on `layout_of`, `cur_span`, and projection/read/write helpers available on `InterpCx`.
- Machine implementors define storage and policy behind the context while this file provides shared context mechanics.
- rustc query infrastructure calls back through `ctfe_query`, `eval_global`, and constant evaluation paths.

## Risks

- The post-analysis typing-mode invariant is central; using other modes can expose unrevealed opaque types or inconsistent MIR assumptions.
- `from_known_layout` only recomputes in debug builds, so callers must not pass stale or incompatible layouts in optimized builds.
- DST size computation must handle packed alignment, overflow limits, vtables, and extern types carefully; incorrect values affect pointer validity and `size_of_val`/`align_of_val`.
- `unwind_to_block` semantics distinguish cleanup, continue, unreachable, and terminate; mixing return and unwind paths would change UB behavior.
- Error conversion in `eval_mir_constant` assumes `required_consts` prechecking for most machines and deliberately ICEs on unexpected failures.

## Test/build signals

- Compile-time evaluation tests for generics, promoted constants, statics, DST metadata, trait objects, slices, `#[track_caller]`, and unwind/panic behavior exercise this file.
- Debug builds add important assertions for typing mode and layout compatibility.
- Changes should build against rustc layout/ABI trait APIs because many methods are trait-adapter entry points.
- Miri and CTFE tests are useful integration signals because they stress different `Machine` implementations over the same `InterpCx`.
