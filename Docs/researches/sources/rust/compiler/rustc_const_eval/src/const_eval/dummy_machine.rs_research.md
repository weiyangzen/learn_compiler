# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/dummy_machine.rs

## Purpose
This file provides a minimal compile-time interpreter `Machine` implementation for contexts that need layout/projection/tag computations or safe constant inspection without running full CTFE. It is intentionally incomplete for real execution and fails fast for operations outside its narrow purpose.

## Important APIs/Data Structures
- `throw_machine_stop_str!` creates a zero-allocation machine-stop error with a custom display string.
- `DummyMachine` is the machine type.
- The `Machine` implementation disables alignment and validity enforcement, disallows mutable global access, implements limited pointer comparison, and leaves actual calls, panics, intrinsics, frame mutation, and allocation parameter setup unimplemented.

## Control Flow
When used through `InterpCx`, global access checks reject writes and mutable globals while allowing immutable reads. Pointer binary operations support equality and ordering comparisons by converting pointer-shaped immediates to raw bits if they have no provenance; pointer arithmetic reports an unhandled machine stop. Stack reads return an empty stack to support span queries, while execution paths that require frames or function calls panic through `unimplemented!`.

## Dependencies
It depends on the interpreter `Machine` trait, `InterpCx`, pointer arithmetic helpers, MIR constants/allocation types, `FnAbi`, and `HasStaticRootDefId`.

## Integration Points
`const_eval/mod.rs` uses `DummyMachine` in `tag_for_variant_provider` to compute enum variant tags via layout operations without full CTFE. Other compiler utilities can instantiate it for const-value inspection where interpretation should not proceed.

## Risks
The machine is unsafe to use for general execution because many hooks are unimplemented and validity/alignment checks are disabled. Pointer comparisons only work for provenance-free bit patterns; provenance-bearing pointers bail out. Accidentally routing real const evaluation through this machine would cause panics or missed CTFE invariants.

## Test/Build Signals
Signals include `tag_for_variant_provider` tests, enum layout/tag tests, and any const-prop path that uses dummy evaluation. Build errors would surface if the `Machine` trait gains required methods or if layout APIs change.
