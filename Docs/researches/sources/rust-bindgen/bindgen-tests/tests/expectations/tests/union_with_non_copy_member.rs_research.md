# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/union_with_non_copy_member.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/union_with_non_copy_member.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on union layout and safe Rust representation of overlapping storage. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: __BindgenUnionField<T>, NonCopyType, WithBindgenGeneratedWrapper, WithDefaultWrapper.
- unions: WithManuallyDrop.
- constants: fn, unsafe.
- Data/layout signals: 9 public fields including foo, non_copy_type, bar, bindgen_union_field.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Default.
- Data/layout signals: PhantomData markers for unused or indirect template parameters.
- Scale: 143 line(s), with extracted counts of 4 struct/class item(s), 1 union item(s), 0 alias/typedef item(s), 0 function item(s), and 9 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- inherent impl methods are present on __BindgenUnionField<T>.
- trait impls include ::std::default::Default for __BindgenUnionField, ::std::clone::Clone for __BindgenUnionField, ::std::marker::Copy for __BindgenUnionField, ::std::fmt::Debug for __BindgenUnionField, ::std::hash::Hash for __BindgenUnionField, ::std::cmp::PartialEq for __BindgenUnionField, ::std::cmp::Eq for __BindgenUnionField, Default for WithBindgenGeneratedWrapper, and 2 more.
- const layout checks use std::mem::offset_of! and compile-time indexing.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C signed int.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- std::marker PhantomData.
- std::fmt Debug support.
- std::default.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 4 size, 4 alignment, and 7 field-offset expectations.
- union field reads require the caller to know which C variant is active.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- incorrect template-parameter usage would affect variance, auto traits, or drop checking.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
