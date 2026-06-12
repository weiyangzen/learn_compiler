# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/win32-dtors.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/win32-dtors.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on target-specific ABI emission. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: CppObj, CppObj2__bindgen_vtable, CppObj2, CppObj3, CppObj4.
- functions: CppObj_CppObj, CppObj_CppObj_destructor, new, destruct, CppObj2_CppObj2, CppObj2_CppObj2_destructor, CppObj3_CppObj3, CppObj3_CppObj3_destructor, CppObj4_CppObj4, CppObj4_CppObj4_destructor.
- Data/layout signals: 7 public fields including x, vtable_, _base.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Default.
- Data/layout signals: 9 raw pointer occurrences.
- Scale: 146 line(s), with extracted counts of 5 struct/class item(s), 0 union item(s), 0 alias/typedef item(s), 21 function item(s), and 7 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- inherent impl methods are present on CppObj, CppObj2, CppObj3, CppObj4.
- trait impls include Default for CppObj2, Default for CppObj3, Default for CppObj4.
- extern declarations expose imported symbols; runtime execution stays in linked native code.
- const layout checks use std::mem::offset_of! and compile-time indexing.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C signed int, C void.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- extern ABIs: C.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 4 size, 4 alignment, and 4 field-offset expectations.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- raw pointer signatures rely on caller-side lifetime, nullability, and aliasing discipline.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- Function and ABI declarations are compile-time signals; most do not exercise linked native behavior in this snapshot.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
