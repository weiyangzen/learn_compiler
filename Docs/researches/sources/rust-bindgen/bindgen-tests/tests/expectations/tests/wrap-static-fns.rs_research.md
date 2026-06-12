# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/wrap-static-fns.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/wrap-static-fns.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on unsafe operation wrapping in generated Rust. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: __va_list_tag.
- type aliases: func, foo, __builtin_va_list.
- constants: foo_BAR.
- functions: foo, bar, takes_ptr, takes_fn_ptr, takes_fn, takes_alias, takes_qualified, takes_enum, nevermore, takes_fn_with_no_args, and 4 more.
- Data/layout signals: 4 public fields including gp_offset, fp_offset, overflow_arg_area, reg_save_area.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug.
- Data/layout signals: 8 raw pointer occurrences.
- Data/layout signals: 2 fixed-size array occurrences.
- Scale: 92 line(s), with extracted counts of 1 struct/class item(s), 0 union item(s), 3 alias/typedef item(s), 28 function item(s), and 4 field/member occurrence(s).

## Control flow
- extern declarations expose imported symbols; runtime execution stays in linked native code.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C signed int, C unsigned int, C void.
- std::option.
- extern ABIs: C.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- no explicit layout assertion block appears in this snapshot.
- raw pointer signatures rely on caller-side lifetime, nullability, and aliasing discipline.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- Function and ABI declarations are compile-time signals; most do not exercise linked native behavior in this snapshot.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
