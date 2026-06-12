# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/transform-op.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/transform-op.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on bindgen snapshot coverage for a focused C/C++ construct. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: __BindgenUnionField<T>, StylePoint<T>, StyleFoo<T>, StyleFoo_Foo_Body<T>, StyleFoo_Bar_Body<T>, StyleFoo_Baz_Body<T>, StyleFoo__bindgen_ty_1, StyleBar<T>, StyleBar_StyleBar1_Body<T>, StyleBar_StyleBar2_Body<T>, and 2 more.
- type aliases: StyleFoo_Tag, StyleBar_Tag.
- constants: fn, unsafe, StyleFoo_Tag_Foo, StyleFoo_Tag_Bar, StyleFoo_Tag_Baz, StyleFoo_Tag_Bazz, StyleBar_Tag_Bar1, StyleBar_Tag_Bar2, StyleBar_Tag_Bar3, StyleBar_Tag_Bar4.
- Data/layout signals: 37 public fields including _phantom_0, x, y, __bindgen_anon_1, foo, bar, baz, bindgen_union_field, tag, z, and 4 more.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Copy, Clone.
- Data/layout signals: PhantomData markers for unused or indirect template parameters.
- Data/layout signals: UnsafeCell in phantom markers to encode invariance.
- Data/layout signals: 2 fixed-size array occurrences.
- Scale: 252 line(s), with extracted counts of 12 struct/class item(s), 0 union item(s), 2 alias/typedef item(s), 0 function item(s), and 37 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- inherent impl methods are present on __BindgenUnionField<T>.
- trait impls include ::std::default::Default for __BindgenUnionField, ::std::clone::Clone for __BindgenUnionField, ::std::marker::Copy for __BindgenUnionField, ::std::fmt::Debug for __BindgenUnionField, ::std::hash::Hash for __BindgenUnionField, ::std::cmp::PartialEq for __BindgenUnionField, ::std::cmp::Eq for __BindgenUnionField, Default for StylePoint, and 10 more.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C signed int.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- std::marker PhantomData.
- std::cell UnsafeCell.
- std::fmt Debug support.
- std::default.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 2 size, 0 alignment, and 0 field-offset expectations.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- incorrect template-parameter usage would affect variance, auto traits, or drop checking.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
