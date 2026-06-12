# Research: sources/rust/tests/run-make/raw-dylib-import-name-type/output.txt

## Purpose

`sources/rust/tests/run-make/raw-dylib-import-name-type/output.txt` is an expected-output or FileCheck fixture for the `raw-dylib-import-name-type` run-make case. It captures textual signals that the harness compares against compiler, linker, or executable output.

## Important APIs/Data Structures

- Text fixture contains 20 nonblank pattern/output lines. Representative entries: `LooksLikeAPrivateGlobal(13)`, `cdecl_fn_undecorated(1)`, `cdecl_fn_undecorated2(10)`, `cdecl_fn_noprefix(2)`, `cdecl_fn_decorated(3)`, `stdcall_fn_undecorated(4)`, `stdcall_fn_undecorated2(14)`, `stdcall_fn_noprefix(5)`; plus 12 more.

## Control Flow

The file has no execution flow. It is read as expected output or FileCheck patterns after a compiler, linker, or binary run has produced text to compare.

## Dependencies

- Depends on the associated `rmake.rs` reading or comparing this text fixture as output expectations.
- Local same-test siblings include `driver.rs`, `extern.c`, `extern.gnu.def`, `extern.msvc.def`, `rmake.rs`.

## Integration Points

The `raw-dylib-import-name-type` harness uses this text as an oracle for stdout, stderr, or FileCheck-style matching after compilation or execution.

## Risks

- The fixture is brittle by design: expected text must track intentional compiler/linker diagnostics while filtering unrelated formatting churn.

## Test/Build Signals

- The associated harness should match compiler, linker, or executable output against this text without missing or extra diagnostic lines.
