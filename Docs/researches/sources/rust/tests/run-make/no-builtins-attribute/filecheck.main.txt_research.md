# Research: sources/rust/tests/run-make/no-builtins-attribute/filecheck.main.txt

## Purpose

`sources/rust/tests/run-make/no-builtins-attribute/filecheck.main.txt` is an expected-output or FileCheck fixture for the `no-builtins-attribute` run-make case. It captures textual signals that the harness compares against compiler, linker, or executable output.

## Important APIs/Data Structures

- Text fixture contains 4 nonblank pattern/output lines. Representative entries: `CHECK: declare{{.*}} void @foo()`, `CHECK-SAME: #[[ATTR_3:[0-9]+]]`, `CHECK: attributes #[[ATTR_3]]`, `CHECK-SAME: no-builtins`.

## Control Flow

The file has no execution flow. It is read as expected output or FileCheck patterns after a compiler, linker, or binary run has produced text to compare.

## Dependencies

- Depends on the associated `rmake.rs` reading or comparing this text fixture as output expectations.
- Local same-test siblings include `main.rs`, `no_builtins.rs`, `rmake.rs`.

## Integration Points

The `no-builtins-attribute` harness uses this text as an oracle for stdout, stderr, or FileCheck-style matching after compilation or execution.

## Risks

- The fixture is brittle by design: expected text must track intentional compiler/linker diagnostics while filtering unrelated formatting churn.

## Test/Build Signals

- The associated harness should match compiler, linker, or executable output against this text without missing or extra diagnostic lines.
