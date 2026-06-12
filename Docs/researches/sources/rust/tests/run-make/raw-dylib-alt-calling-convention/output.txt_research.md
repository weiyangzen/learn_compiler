# Research: sources/rust/tests/run-make/raw-dylib-alt-calling-convention/output.txt

## Purpose

`sources/rust/tests/run-make/raw-dylib-alt-calling-convention/output.txt` is an expected-output or FileCheck fixture for the `raw-dylib-alt-calling-convention` run-make case. It captures textual signals that the harness compares against compiler, linker, or executable output.

## Important APIs/Data Structures

- Text fixture contains 18 nonblank pattern/output lines. Representative entries: `stdcall_fn_1(14)`, `stdcall_fn_2(16, 3.5)`, `stdcall_fn_3(3.5)`, `stdcall_fn_4(1, 2, 3.0)`, `stdcall_fn_5(S { x: 1, y: 2 }, 16)`, `stdcall_fn_6(S { x: 10, y: 12 })`, `stdcall_fn_7(S2 { x: 15, y: 16 }, 3)`, `stdcall_fn_8(S3 { x: [1, 2, 3, 4, 5] }, S3 { x: [6, 7, 8, 9, 10] })`; plus 10 more.

## Control Flow

The file has no execution flow. It is read as expected output or FileCheck patterns after a compiler, linker, or binary run has produced text to compare.

## Dependencies

- Depends on the associated `rmake.rs` reading or comparing this text fixture as output expectations.
- Local same-test siblings include `driver.rs`, `extern.c`, `lib.rs`, `output.msvc.txt`, `rmake.rs`.

## Integration Points

The `raw-dylib-alt-calling-convention` harness uses this text as an oracle for stdout, stderr, or FileCheck-style matching after compilation or execution.

## Risks

- The fixture is brittle by design: expected text must track intentional compiler/linker diagnostics while filtering unrelated formatting churn.

## Test/Build Signals

- The associated harness should match compiler, linker, or executable output against this text without missing or extra diagnostic lines.
