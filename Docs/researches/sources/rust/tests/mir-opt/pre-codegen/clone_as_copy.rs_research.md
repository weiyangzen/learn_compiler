# Research: sources/rust/tests/mir-opt/pre-codegen/clone_as_copy.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `clone as copy` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 43 source line(s), with about 23 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `clone_as_copy`, `enum_clone_as_copy`.
- structs `AllCopy`, `NestCopy`; enums `Enum1`.

## Control Flow
The source creates conditional branch so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR clone_as_copy.clone_as_copy.runtime-optimized.after.mir`; `EMIT_MIR clone_as_copy.enum_clone_as_copy.runtime-optimized.after.mir`.
Representative assertions: `CHECK-LABEL: fn clone_as_copy(`; `CHECK: let [[DEAD_VAR:_.*]]: &AllCopy;`; `CHECK: bb0: {`; `CHECK-NEXT: DBG: [[DEAD_VAR]] = &((*_1).1: AllCopy)`; `CHECK-NEXT: _0 = copy (*_1);`; plus 5 more.

## Dependencies
- compile flags: `compile-flags: -Cdebuginfo=full`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- expected MIR output is tightly coupled to optimizer pass ordering and textual diff stability.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -Cdebuginfo=full`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 10 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
