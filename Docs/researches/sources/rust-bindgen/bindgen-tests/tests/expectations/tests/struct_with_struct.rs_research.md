# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/struct_with_struct.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/struct_with_struct.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on struct layout, nesting, packing, or field translation. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: foo, foo__bindgen_ty_1.
- Data/layout signals: 3 public fields including bar, x, y.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Default, Copy, Clone, Hash, PartialEq, Eq.
- Scale: 32 line(s), with extracted counts of 2 struct/class item(s), 0 union item(s), 0 alias/typedef item(s), 0 function item(s), and 3 field/member occurrence(s).

## Control flow
- const layout checks use std::mem::offset_of! and compile-time indexing.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C unsigned int.
- std::mem layout/initialization APIs.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 2 size, 2 alignment, and 3 field-offset expectations.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
