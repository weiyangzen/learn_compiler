# Research: sources/rust-bindgen/bindgen-tests/tests/headers/abi-override.h

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/headers/abi-override.h` is a C/C++ header fixture in the rust-bindgen test corpus. It focuses on target-specific ABI emission; input-header coverage for bindgen regression tests. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- functions: foo, bar, baz, qux, void.
- Data/layout signals: annotations: ABI override flags.
- Data/layout signals: bindgen flags: --override-abi=foo=fastcall --override-abi=bar=stdcall --override-abi=boo=efiapi --override-abi=foobar=efiapi --override-abi qux=system --raw-line '#![cfg(target = "i686-pc-windows-msvc")]'.
- Scale: 10 line(s), with extracted counts of 0 struct/class item(s), 0 union item(s), 0 alias/typedef item(s), 6 function item(s), and 0 field/member occurrence(s).

## Control flow
- The header declares callable C/C++ symbols; generated Rust should expose compatible extern signatures.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- test harness consumes bindgen-flags comments.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/headers`, so it integrates as parser input for one or more expectation snapshots.
- Comments such as `bindgen-flags` or `rustbindgen` annotations are consumed by the test harness or bindgen itself, not by ordinary C++ compilation alone.
- The header is a boundary between clang AST interpretation and bindgen Rust emission.

## Risks
- doc-comment directives must survive clang parsing and be interpreted consistently by bindgen.
- function signature or ABI drift changes generated extern declarations.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- This header is an input fixture; the primary signal is the generated expectation Rust produced from it by the bindgen test harness.
- The leading bindgen-flags comment is part of the test contract and changes parser options or generated raw lines.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
