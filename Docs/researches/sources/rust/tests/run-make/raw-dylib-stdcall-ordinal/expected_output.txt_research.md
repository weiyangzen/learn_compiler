# Research: sources/rust/tests/run-make/raw-dylib-stdcall-ordinal/expected_output.txt

## Purpose

`sources/rust/tests/run-make/raw-dylib-stdcall-ordinal/expected_output.txt` is an expected-output or FileCheck fixture for the `raw-dylib-stdcall-ordinal` run-make case. It captures textual signals that the harness compares against compiler, linker, or executable output.

## Important APIs/Data Structures

- Text fixture contains 2 nonblank pattern/output lines. Representative entries: `exported_function_stdcall(6)`, `exported_function_fastcall(125)`.

## Control Flow

The file has no execution flow. It is read as expected output or FileCheck patterns after a compiler, linker, or binary run has produced text to compare.

## Dependencies

- Depends on the associated `rmake.rs` reading or comparing this text fixture as output expectations.
- Local same-test siblings include `driver.rs`, `exporter-gnu.def`, `exporter-msvc.def`, `exporter.c`, `lib.rs`, `rmake.rs`.

## Integration Points

The `raw-dylib-stdcall-ordinal` harness uses this text as an oracle for stdout, stderr, or FileCheck-style matching after compilation or execution.

## Risks

- The fixture is brittle by design: expected text must track intentional compiler/linker diagnostics while filtering unrelated formatting churn.

## Test/Build Signals

- The associated harness should match compiler, linker, or executable output against this text without missing or extra diagnostic lines.
