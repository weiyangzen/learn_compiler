# Research: sources/rust/tests/mir-opt/reference_prop.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around reference prop for `reference prop` and anchors expected MIR changes through 11 emitted MIR target(s).
The file has 894 source line(s), with about 446 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `opaque`, `reference_propagation`, `reference_propagation_mut`, `reference_propagation_const_ptr`, `reference_propagation_mut_ptr`, `read_through_raw`, `multiple_storage`, `dominate_storage`, `maybe_dead`, `mut_raw_then_mut_shr`, `unique_with_copies`, `debuginfo`, plus 2 more; impl blocks for `Sized) `; macros/calls of interest `mir`.
- structs `T`.
- Language gates are part of the API surface under test: `core_intrinsics`, `custom_mir`.

## Control Flow
The source creates match dispatch, conditional branch, for loop, unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR reference_prop.reference_propagation.ReferencePropagation.diff`; `EMIT_MIR reference_prop.reference_propagation_mut.ReferencePropagation.diff`; `EMIT_MIR reference_prop.reference_propagation_const_ptr.ReferencePropagation.diff`; `EMIT_MIR reference_prop.reference_propagation_mut_ptr.ReferencePropagation.diff`; `EMIT_MIR reference_prop.read_through_raw.ReferencePropagation.diff`; plus 6 more.
Representative assertions: `CHECK-LABEL: fn reference_propagation(`; `CHECK: bb0: {`; `CHECK: [[a:_.*]] = const 5_usize;`; `CHECK: [[b:_.*]] = &[[a]];`; `CHECK: [[c:_.*]] = copy [[a]];`; plus 239 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`, `use std::intrinsics::mir::*`, `use std::intrinsics::mir::*`, `use std::intrinsics::mir::*`.
- feature gates: `core_intrinsics`, `custom_mir`.
- compile flags: `compile-flags: -Zlint-mir=no`.
- platform/test constraints: `needs-unwind`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: ReferencePropagation`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- generic substitution and monomorphization can change MIR shape.
- storage-live/dead placement is sensitive to local lifetime analysis.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 3 compiletest directive(s), including `compile-flags: -Zlint-mir=no`, `test-mir-pass: ReferencePropagation`, `needs-unwind`.
- 11 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 244 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
