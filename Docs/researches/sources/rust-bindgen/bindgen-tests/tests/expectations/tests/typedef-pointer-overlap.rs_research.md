# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/typedef-pointer-overlap.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/typedef-pointer-overlap.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on type alias and type-reference translation. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: foo, bar, baz.
- unions: cat.
- type aliases: foo_ptr, bar_ptr, baz_ptr, cat_ptr, mad, mad_ptr.
- constants: mad_scientist.
- functions: takes_foo_ptr, takes_foo_struct, takes_bar_ptr, takes_bar_struct, takes_baz_ptr, takes_baz_struct, takes_cat_ptr, takes_cat_union, takes_mad_ptr, takes_mad_enum.
- Data/layout signals: 3 public fields including inner, standard_issue.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Default, Copy, Clone.
- Data/layout signals: 5 raw pointer occurrences.
- Data/layout signals: 1 fixed-size array occurrences.
- Scale: 88 line(s), with extracted counts of 3 struct/class item(s), 1 union item(s), 6 alias/typedef item(s), 20 function item(s), and 3 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- trait impls include Default for cat.
- extern declarations expose imported symbols; runtime execution stays in linked native code.
- const layout checks use std::mem::offset_of! and compile-time indexing.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C char, C signed int, C unsigned int.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- extern ABIs: C.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 3 size, 3 alignment, and 3 field-offset expectations.
- union field reads require the caller to know which C variant is active.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- raw pointer signatures rely on caller-side lifetime, nullability, and aliasing discipline.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- Function and ABI declarations are compile-time signals; most do not exercise linked native behavior in this snapshot.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
