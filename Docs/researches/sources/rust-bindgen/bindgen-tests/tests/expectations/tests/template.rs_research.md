# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/template.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/template.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on C++ template lowering, specialization, or alias behavior. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: Foo<T>, B<T>, mozilla_Foo, C, D, D_U<Z>, Rooted<T>, RootedContainer, WithDtor<T>, PODButContainsDtor, and 12 more.
- type aliases: D_MyFoo, WithDtorIntFwd.
- functions: bar.
- Data/layout signals: 56 public fields including _phantom_0, m_member, m_member_ptr, m_member_arr, mB, mBConstPtr, mBConstStructPtr, mBConstStructPtrArray, mBConst, mBVolatile, and 26 more.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Hash, PartialEq, Eq, Copy, Clone, Default.
- Data/layout signals: PhantomData markers for unused or indirect template parameters.
- Data/layout signals: UnsafeCell in phantom markers to encode invariance.
- Data/layout signals: 43 raw pointer occurrences.
- Data/layout signals: 20 fixed-size array occurrences.
- Scale: 567 line(s), with extracted counts of 22 struct/class item(s), 0 union item(s), 2 alias/typedef item(s), 2 function item(s), and 56 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- trait impls include Default for Foo, Default for B, Default for C, Default for D_U, Default for D, Default for Rooted, Default for RootedContainer, Default for WithDtor, and 9 more.
- extern declarations expose imported symbols; runtime execution stays in linked native code.
- const layout checks use std::mem::offset_of! and compile-time indexing.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C signed int, C unsigned int, C void.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- std::marker PhantomData.
- std::cell UnsafeCell.
- extern ABIs: C.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 26 size, 5 alignment, and 19 field-offset expectations.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- incorrect template-parameter usage would affect variance, auto traits, or drop checking.
- raw pointer signatures rely on caller-side lifetime, nullability, and aliasing discipline.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- Function and ABI declarations are compile-time signals; most do not exercise linked native behavior in this snapshot.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
