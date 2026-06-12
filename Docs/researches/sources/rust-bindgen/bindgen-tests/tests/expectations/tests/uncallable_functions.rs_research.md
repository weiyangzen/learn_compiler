# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/uncallable_functions.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/uncallable_functions.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on bindgen snapshot coverage for a focused C/C++ construct. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: Test__bindgen_vtable, Test.
- functions: Test_b, Test_c, b, c, Test_a.
- Data/layout signals: 2 public fields including Test_a, vtable_.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Copy, Clone.
- Data/layout signals: 5 raw pointer occurrences.
- Scale: 47 line(s), with extracted counts of 2 struct/class item(s), 0 union item(s), 0 alias/typedef item(s), 8 function item(s), and 2 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- inherent impl methods are present on Test.
- trait impls include Default for Test.
- extern declarations expose imported symbols; runtime execution stays in linked native code.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C void.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- extern ABIs: C.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 1 size, 1 alignment, and 0 field-offset expectations.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- raw pointer signatures rely on caller-side lifetime, nullability, and aliasing discipline.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- Function and ABI declarations are compile-time signals; most do not exercise linked native behavior in this snapshot.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
