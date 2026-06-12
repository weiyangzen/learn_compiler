# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/zero-sized-array.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/zero-sized-array.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on array and pointer boundary representation. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: __IncompleteArrayField<T>, ZeroSizedArray, ContainsZeroSizedArray, InheritsZeroSizedArray, DynamicallySizedArray, ContainsDynamicallySizedArray.
- constants: fn.
- functions: as_ptr, as_mut_ptr, as_slice, as_mut_slice.
- Data/layout signals: 5 public fields including arr, zsa, _base, dsa.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Default, Debug.
- Data/layout signals: flexible/incomplete array helper.
- Data/layout signals: PhantomData markers for unused or indirect template parameters.
- Data/layout signals: 6 raw pointer occurrences.
- Data/layout signals: 1 fixed-size array occurrences.
- Scale: 116 line(s), with extracted counts of 6 struct/class item(s), 0 union item(s), 0 alias/typedef item(s), 4 function item(s), and 5 field/member occurrence(s).

## Control flow
- inherent impl methods are present on __IncompleteArrayField<T>.
- trait impls include ::std::fmt::Debug for __IncompleteArrayField.
- extern declarations expose imported symbols; runtime execution stays in linked native code.
- const layout checks use std::mem::offset_of! and compile-time indexing.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C char.
- std::mem layout/initialization APIs.
- std::marker PhantomData.
- std::slice from_raw_parts helpers.
- std::fmt Debug support.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 5 size, 5 alignment, and 4 field-offset expectations.
- incorrect template-parameter usage would affect variance, auto traits, or drop checking.
- raw pointer signatures rely on caller-side lifetime, nullability, and aliasing discipline.
- flexible array helpers require caller-supplied lengths for slices.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- Function and ABI declarations are compile-time signals; most do not exercise linked native behavior in this snapshot.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
