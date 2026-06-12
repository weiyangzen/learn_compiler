# Research: sources/rust/tests/crashes/project-to-simd-array-field.rs

## Purpose
- Crash regression test that preserves a previously problematic compiler input as a known-bug or diagnostics case.
- It includes 6 check/comment expectation lines, so the observable contract is the generated output text rather than normal program output.
- The `known-bug` directive records that the input is intentionally retained even if the current compiler still fails it.
- Source has 33 lines and lives in `sources/rust/tests/crashes`.
- Detected 2 compiletest directive lines.
- Extracted 4 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `to_array3`: function declared as `fn to_array3(a: i32x3) -> [i32`.
- `simd_add_self_then_return_array_packed`: public function declared as `pub fn simd_add_self_then_return_array_packed(a: i32x3) -> [i32`.
- `i32x3`: data type declared as `struct i32x3([i32`.
- `_`: compile-time/global item declared as `const _: () = { assert!(size_of::<i32x3>() == 16) };`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Unsafe operations are intentionally present and make backend lowering or validity assumptions part of the test surface.
- Panic-capable calls are part of the observable control flow or codegen item set.

## Dependencies
- `//@compile-flags: -Copt-level=3`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- FileCheck/compiletest output matching consumes `CHECK`-style comments embedded next to the relevant code.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Crash tests integrate with compile-fail/known-bug handling to preserve regressions in the compiler test suite.

## Risks
- Known-bug tests can change status when compiler behavior is fixed; research should distinguish expected failure from unexpected regression.
- Unsafe code or inline assembly can depend on target-specific validity and backend details.
- Crash reproducers are often minimized and semantically odd; simplifying them further can remove the triggering compiler path.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ known-bug: #137108; //@compile-flags: -Copt-level=3.
- Output checks: 6 check-like lines constrain emitted IR, debugger output, coverage output, or diagnostics.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ known-bug: #137108; //@compile-flags: -Copt-level=3.
- Representative checks: // CHECK-LABEL: simd_add_self_then_return_array_packed(; // CHECK-SAME: ptr{{.+}}sret{{.+}}%[[RET:.+]],; // CHECK-SAME: ptr{{.+}}%a); // CHECK: %[[T1:.+]] = load <3 x i32>, ptr %a; // CHECK: %[[T2:.+]] = shl <3 x i32> %[[T1]], <i32 1, i32 1, i32 1>.
