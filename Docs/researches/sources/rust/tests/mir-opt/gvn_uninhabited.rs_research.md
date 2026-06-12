# Research: sources/rust/tests/mir-opt/gvn_uninhabited.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn uninhabited` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 24 source line(s), with about 14 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `f`, `main`.
- enums `E`.
- Language gates are part of the API surface under test: `never_type`.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR gvn_uninhabited.f.GVN.diff`.

## Dependencies
- feature gates: `never_type`.
- compile flags: `compile-flags: -O`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 3 compiletest directive(s), including `test-mir-pass: GVN`, `compile-flags: -O`, `skip-filecheck`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
