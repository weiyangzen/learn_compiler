# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/union_with_nesting.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/union_with_nesting.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on union layout and safe Rust representation of overlapping storage. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: foo__bindgen_ty_1.
- unions: foo, foo__bindgen_ty_1__bindgen_ty_1, foo__bindgen_ty_1__bindgen_ty_2.
- Data/layout signals: 8 public fields including a, __bindgen_anon_1, __bindgen_anon_2, b1, b2, c1, c2.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Copy, Clone.
- Scale: 105 line(s), with extracted counts of 1 struct/class item(s), 3 union item(s), 0 alias/typedef item(s), 0 function item(s), and 8 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- trait impls include Default for foo__bindgen_ty_1__bindgen_ty_1, Default for foo__bindgen_ty_1__bindgen_ty_2, Default for foo__bindgen_ty_1, Default for foo.
- const layout checks use std::mem::offset_of! and compile-time indexing.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C unsigned int, C unsigned short.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 4 size, 4 alignment, and 5 field-offset expectations.
- union field reads require the caller to know which C variant is active.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
