# Research: sources/rust/compiler/rustc_const_eval/src/interpret/call.rs

## Purpose
This file implements interpreter function-call setup and return mechanics for concrete MIR bodies. It validates ABI compatibility, initializes callee frames and arguments, handles RustCall untupling, variadics, virtual dispatch, in-place argument protection, and return value transfer.

## Important APIs/Data Structures
- `FnArg` represents a copied operand or an in-place memory argument.
- `copy_fn_args`, `fn_arg_project_field`, `pass_argument`, `init_stack_frame`, and `init_fn_call` are the main call setup APIs.
- ABI helpers `unfold_transparent`, `unfold_npo`, `layout_compat`, and `check_argument_compat` implement rustc's guaranteed compatibility rules.
- `assert_virtual_instance_matches_concrete` validates virtual dispatch resolution against concrete lookup.
- Return-related code uses `ReturnContinuation`, `ReturnAction`, frame destinations, and interpreter frame stack helpers.

## Control Flow
Call initiation resolves the `FnVal`. Extra machine functions are delegated to `M::call_extra_fn`; intrinsics go through `M::call_intrinsic` and optional fallback bodies; ordinary callable instances ask `M::find_mir_or_eval_fn` for MIR. RustCall ABI untuples the final argument before frame setup. `init_stack_frame` computes callee ABI, checks calling convention/variadic compatibility/target features, pushes a raw frame, then walks callee locals and caller ABI arguments to make locals live and copy values. Variadic callees allocate a `VaList`; spread arguments fill tuple fields. Return ABI compatibility and in-place return protection are checked before marking the frame ready. Virtual calls unwrap the receiver to a dyn trait pointer, read the vtable method entry, adjust receiver type, and re-enter normal call setup for the concrete method.

## Dependencies
The file depends on MIR bodies/places, `FnAbi`/`ArgAbi`, layout computation, `Machine` hooks, `RetagMode`, `FnVal`, provenance-aware operands/places, vtable APIs, target feature checks, and tracing macros.

## Integration Points
`machine.rs` supplies CTFE-specific implementations of the machine hooks used here. The generic interpreter stepper calls these functions for terminators that invoke functions and for returning from frames. `cast.rs` and vtable/type-id utilities provide pointer and trait-object support used by virtual dispatch.

## Risks
ABI compatibility is subtle: the file deliberately accepts transparent wrappers, guaranteed NPO types, compatible pointers, and matching integer widths while rejecting accidental target-only compatibility. Variadic handling, caller-location elision, and spread arguments all require exact ABI/body agreement. In-place argument protection and return-place protection are aliasing/soundness boundaries. Virtual dispatch relies on vtable layout and `DispatchFromDyn`-style receiver unwrapping.

## Test/Build Signals
Signals include interpreter tests for normal calls, closures/RustCall ABI, variadic functions, transparent wrappers, option NPO ABI, wide pointers, virtual dyn calls, target-feature errors, ABI mismatch UB, in-place arguments, and return ABI mismatches. Build failures often follow from `InstanceKind`, `FnAbi`, or MIR argument layout changes.
