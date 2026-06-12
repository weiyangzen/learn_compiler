# Research: sources/rust/compiler/rustc_mir_transform/src/sanity_check.rs

## Purpose
This file defines a thin `SanityCheck` MIR lint wrapper around the rustc dataflow `rustc_peek` sanity checker.

## Important APIs/Data Structures
The only local type is `SanityCheck`, implementing `crate::MirLint<'tcx>`. It accepts `TyCtxt` and immutable `Body`.

## Control Flow
`run_lint` delegates directly to `rustc_mir_dataflow::rustc_peek::sanity_check(tcx, body)`.

## Dependencies
It depends on MIR `Body`, `TyCtxt`, the crate lint trait, and `rustc_mir_dataflow::rustc_peek`.

## Integration Points
The lint is intended for pass-manager lint execution and checks dataflow-related assumptions encoded by `rustc_peek` instrumentation.

## Risks
The adapter has little local risk, but pipeline placement matters. Running before required MIR shape invariants are established or after instrumentation has been removed could make the check ineffective or noisy.

## Test/Build Signals
Signals are rustc-peek/dataflow tests, `-Zlint-mir`, and validation/lint output after pass-manager stages.
