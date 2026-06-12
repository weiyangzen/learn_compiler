# Research: sources/rust/tests/run-make/pgo-branch-weights/filecheck-patterns.txt

## Purpose

`sources/rust/tests/run-make/pgo-branch-weights/filecheck-patterns.txt` is an expected-output or FileCheck fixture for the `pgo-branch-weights` run-make case. It captures textual signals that the harness compares against compiler, linker, or executable output.

## Important APIs/Data Structures

- Text fixture contains 16 nonblank pattern/output lines. Representative entries: `# First, establish that certain !prof labels are attached to the expected`, `# functions and branching instructions.`, `CHECK: define void @function_called_twice(i32 {{.*}} !prof [[function_called_twice_id:![0-9]+]] {`, `CHECK: br i1 {{.*}}, label {{.*}}, label {{.*}}, !prof [[branch_weights0:![0-9]+]]`, `CHECK: define void @function_called_42_times(i32{{.*}} %c) {{.*}} !prof [[function_called_42_times_id:![0-9]+]] {`, `CHECK: switch i32 %c, label {{.*}} [`, `CHECK-NEXT: i32 97, label {{.*}}`, `CHECK-NEXT: i32 98, label {{.*}}`; plus 8 more.

## Control Flow

The file has no execution flow. It is read as expected output or FileCheck patterns after a compiler, linker, or binary run has produced text to compare.

## Dependencies

- Depends on the associated `rmake.rs` reading or comparing this text fixture as output expectations.
- Local same-test siblings include `interesting.rs`, `main.rs`, `opaque.rs`, `rmake.rs`.

## Integration Points

The `pgo-branch-weights` harness uses this text as an oracle for stdout, stderr, or FileCheck-style matching after compilation or execution.

## Risks

- The fixture is brittle by design: expected text must track intentional compiler/linker diagnostics while filtering unrelated formatting churn.

## Test/Build Signals

- The associated harness should match compiler, linker, or executable output against this text without missing or extra diagnostic lines.
