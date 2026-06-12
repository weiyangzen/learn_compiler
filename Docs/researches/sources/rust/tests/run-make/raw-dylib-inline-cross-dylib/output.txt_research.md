# Research: sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/output.txt

## Purpose

`sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/output.txt` is an expected-output or FileCheck fixture for the `raw-dylib-inline-cross-dylib` run-make case. It captures textual signals that the harness compares against compiler, linker, or executable output.

## Important APIs/Data Structures

- Text fixture contains 6 nonblank pattern/output lines. Representative entries: `extern_fn_1`, `extern_fn_2 in extern_2`, `extern_fn_2 in extern_1`, `extern_fn_1`, `extern_fn_2 in extern_2`, `extern_fn_2 in extern_2`.

## Control Flow

The file has no execution flow. It is read as expected output or FileCheck patterns after a compiler, linker, or binary run has produced text to compare.

## Dependencies

- Depends on the associated `rmake.rs` reading or comparing this text fixture as output expectations.
- Local same-test siblings include `driver.rs`, `extern_1.c`, `extern_2.c`, `lib.rs`, `lib_wrapper.rs`, `rmake.rs`.

## Integration Points

The `raw-dylib-inline-cross-dylib` harness uses this text as an oracle for stdout, stderr, or FileCheck-style matching after compilation or execution.

## Risks

- The fixture is brittle by design: expected text must track intentional compiler/linker diagnostics while filtering unrelated formatting churn.

## Test/Build Signals

- The associated harness should match compiler, linker, or executable output against this text without missing or extra diagnostic lines.
