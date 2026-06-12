# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/wrap_unsafe_ops_class.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/wrap_unsafe_ops_class.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on unsafe operation wrapping in generated Rust. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: __IncompleteArrayField<T>, C, C_with_zero_length_array, C_with_zero_length_array_2, C_with_incomplete_array, C_with_incomplete_array_2, C_with_zero_length_array_and_incomplete_array, C_with_zero_length_array_and_incomplete_array_2, WithDtor, IncompleteArrayNonCopiable, and 2 more.
- unions: Union.
- constants: fn.
- functions: as_ptr, as_mut_ptr, as_slice, as_mut_slice, RealAbstractionWithTonsOfMethods_bar, RealAbstractionWithTonsOfMethods_bar1, RealAbstractionWithTonsOfMethods_bar2, RealAbstractionWithTonsOfMethods_sta, bar, bar1, and 2 more.
- Data/layout signals: 26 public fields including a, big_array, zero_length_array, incomplete_array, b, whatever, d, i, data, _address.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Default, Debug, Copy, Clone.
- Data/layout signals: flexible/incomplete array helper.
- Data/layout signals: PhantomData markers for unused or indirect template parameters.
- Data/layout signals: 10 raw pointer occurrences.
- Data/layout signals: 5 fixed-size array occurrences.
- Scale: 210 line(s), with extracted counts of 12 struct/class item(s), 1 union item(s), 0 alias/typedef item(s), 18 function item(s), and 26 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- inherent impl methods are present on __IncompleteArrayField<T>, RealAbstractionWithTonsOfMethods.
- trait impls include ::std::fmt::Debug for __IncompleteArrayField, Default for C, Default for C_with_zero_length_array, Default for C_with_incomplete_array, Default for C_with_zero_length_array_and_incomplete_array, Default for IncompleteArrayNonCopiable, Default for Union, Default for WithUnion.
- extern declarations expose imported symbols; runtime execution stays in linked native code.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C signed int, C char, C void.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- std::marker PhantomData.
- std::slice from_raw_parts helpers.
- std::fmt Debug support.
- extern ABIs: C.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- no explicit layout assertion block appears in this snapshot.
- union field reads require the caller to know which C variant is active.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- incorrect template-parameter usage would affect variance, auto traits, or drop checking.
- raw pointer signatures rely on caller-side lifetime, nullability, and aliasing discipline.
- flexible array helpers require caller-supplied lengths for slices.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- Function and ABI declarations are compile-time signals; most do not exercise linked native behavior in this snapshot.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
