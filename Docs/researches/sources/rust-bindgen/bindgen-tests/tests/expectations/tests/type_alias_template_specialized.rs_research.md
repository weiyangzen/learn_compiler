# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/type_alias_template_specialized.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/type_alias_template_specialized.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on C++ template lowering, specialization, or alias behavior; type alias and type-reference translation. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: Rooted.
- type aliases: MaybeWrapped.
- Data/layout signals: 1 public fields including ptr.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Copy, Clone.
- Scale: 33 line(s), with extracted counts of 1 struct/class item(s), 0 union item(s), 1 alias/typedef item(s), 0 function item(s), and 1 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- trait impls include Default for Rooted.
- const layout checks use std::mem::offset_of! and compile-time indexing.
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
- layout assertions cover 2 size, 1 alignment, and 1 field-offset expectations.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- The embedded const assertions also make `cargo test`/compile fail if Rust layout no longer matches the captured C/C++ ABI.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
