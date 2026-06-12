# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/unsorted-items.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/unsorted-items.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on bindgen snapshot coverage for a focused C/C++ construct. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: Point, Angle.
- type aliases: number.
- constants: NUMBER.
- functions: foo, bar, baz.
- Data/layout signals: 4 public fields including x, y, a, b.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Default, Copy, Clone.
- Scale: 39 line(s), with extracted counts of 2 struct/class item(s), 0 union item(s), 1 alias/typedef item(s), 6 function item(s), and 4 field/member occurrence(s).

## Control flow
- extern declarations expose imported symbols; runtime execution stays in linked native code.
- const layout checks use std::mem::offset_of! and compile-time indexing.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C signed int.
- std::mem layout/initialization APIs.
- extern ABIs: C.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 2 size, 2 alignment, and 4 field-offset expectations.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- Function and ABI declarations are compile-time signals; most do not exercise linked native behavior in this snapshot.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
