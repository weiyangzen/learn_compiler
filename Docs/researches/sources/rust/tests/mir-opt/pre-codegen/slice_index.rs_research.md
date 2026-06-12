# Research: sources/rust/tests/mir-opt/pre-codegen/slice_index.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `slice index` and anchors expected MIR changes through 6 emitted MIR target(s).
The file has 60 source line(s), with about 21 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `slice_index_usize`, `slice_get_mut_usize`, `slice_index_range`, `slice_get_unchecked_mut_range`, `slice_ptr_get_unchecked_range`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `slice_ptr_get`.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR slice_index.slice_index_usize.runtime-optimized.after.mir`; `EMIT_MIR slice_index.slice_get_mut_usize.runtime-optimized.after.mir`; `EMIT_MIR slice_index.slice_index_range.runtime-optimized.after.mir`; `EMIT_MIR slice_index.slice_get_unchecked_mut_range.runtime-optimized.after.mir`; plus 1 more.
Representative assertions: `CHECK-LABEL: slice_index_usize`; `CHECK: [[LEN:_[0-9]+]] = PtrMetadata(copy _1)`; `CHECK: Lt(copy _2, copy [[LEN]])`; `CHECK-NOT: precondition_check`; `CHECK: _0 = copy (*_1)[_2];`; plus 20 more.

## Dependencies
- import statements: `use std::ops::Range`.
- feature gates: `slice_ptr_get`.
- compile flags: `compile-flags: -O -C debuginfo=0 -Zmir-opt-level=2 -Z ub-checks=yes`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -O -C debuginfo=0 -Zmir-opt-level=2 -Z ub-checks=yes`.
- 6 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 25 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
