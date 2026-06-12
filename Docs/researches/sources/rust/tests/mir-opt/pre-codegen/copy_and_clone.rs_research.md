# Research: sources/rust/tests/mir-opt/pre-codegen/copy_and_clone.rs

## Purpose
This Rust compiler test exercises runtime-optimized MIR before code generation for `copy and clone` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 249 source line(s), with about 215 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `intra_clone`, `inter_clone`, `dav1dsequenceheader_copy`.
- structs `mv`, `MaskedInterIntraPredMode`, `Av1BlockInter1d`, `Av1BlockInterNd`, `Av1BlockInter`, `Av1BlockIntra`; enums `CompInterType`, `MotionMode`, `DrlProximity`, `TxfmSize`, `Filter2d`, `InterIntraType`; type aliases `Dav1dPixelLayout`, `Dav1dColorPrimaries`, `Dav1dTransferCharacteristics`, `Dav1dMatrixCoefficients`, `Dav1dChromaSamplePosition`, `Dav1dAdaptiveBoolean`.

## Control Flow
Control flow is primarily straight-line calls among 3 functions, designed to make the optimizer transformation easy to isolate.
Representative assertions: `CHECK-LABEL: fn intra_clone(`; `CHECK: [[C:_.*]] = copy (*_1);`; `CHECK: _0 = Av1BlockIntraInter::Intra(move [[C]]);`; `CHECK-LABEL: fn inter_clone(`; `CHECK: [[C:_.*]] = copy (*_1);`; plus 3 more.

## Dependencies
- import statements: `use std::ffi::{c_int, c_uint}`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `revisions: COPY CLONE`.
- 8 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
