# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/union_with_anon_struct_bitfield.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/union_with_anon_struct_bitfield.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on union layout and safe Rust representation of overlapping storage; struct layout, nesting, packing, or field translation; bitfield accessor and storage-unit generation. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: __BindgenBitfieldUnit<Storage>, foo__bindgen_ty_1.
- unions: foo.
- constants: fn, unsafe.
- functions: get_bit, raw_get_bit, set_bit, raw_set_bit, get, raw_get, set, raw_set, set_const, raw_set_const, and 9 more.
- bitfield units over Storage, [u8; N], [u8; 4usize], 
                    [u8; 4usize],
                , and 1 more.
- Data/layout signals: 4 public fields including a, __bindgen_anon_1, _bindgen_align, _bitfield_1.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Copy, Clone, Debug, Default, Eq, Hash, Ord, PartialEq, PartialOrd.
- Data/layout signals: 15 raw pointer occurrences.
- Data/layout signals: 10 fixed-size array occurrences.
- Scale: 645 line(s), with extracted counts of 2 struct/class item(s), 1 union item(s), 0 alias/typedef item(s), 19 function item(s), and 4 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- inherent impl methods are present on __BindgenBitfieldUnit<Storage>, __BindgenBitfieldUnit<[u8; N]>, foo__bindgen_ty_1.
- trait impls include Default for foo.
- extern declarations expose imported symbols; runtime execution stays in linked native code.
- const layout checks use std::mem::offset_of! and compile-time indexing.
- bitfield accessors route reads and writes through generated storage-unit helpers.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C signed int.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- layout assertions cover 2 size, 2 alignment, and 1 field-offset expectations.
- union field reads require the caller to know which C variant is active.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- raw pointer signatures rely on caller-side lifetime, nullability, and aliasing discipline.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- Function and ABI declarations are compile-time signals; most do not exercise linked native behavior in this snapshot.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
