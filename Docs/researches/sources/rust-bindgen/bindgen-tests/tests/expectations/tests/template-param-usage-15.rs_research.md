# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/template-param-usage-15.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/template-param-usage-15.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on template parameter reachability and PhantomData propagation. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: BaseUsesT<T>, CrtpIgnoresU.
- Data/layout signals: 4 public fields including _phantom_0, usage, _base, y.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Copy, Clone.
- Data/layout signals: PhantomData markers for unused or indirect template parameters.
- Data/layout signals: UnsafeCell in phantom markers to encode invariance.
- Data/layout signals: 1 raw pointer occurrences.
- Scale: 32 line(s), with extracted counts of 2 struct/class item(s), 0 union item(s), 0 alias/typedef item(s), 0 function item(s), and 4 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- trait impls include Default for BaseUsesT, Default for CrtpIgnoresU.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- std::os::raw primitives: C signed int.
- std::mem layout/initialization APIs.
- std::ptr raw memory APIs.
- std::marker PhantomData.
- std::cell UnsafeCell.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/expectations/tests`, so it integrates with the expectation-diff side of the bindgen regression suite.
- The declarations are consumed by Rust compilation as the generated output for a paired header with the same scenario name.
- Public item names, derives, repr attributes, raw pointer types, and layout assertions are integration boundaries with bindgen code generation.

## Risks
- no explicit layout assertion block appears in this snapshot.
- zero-initialized Default may be unsound for semantic use even when useful for layout tests.
- incorrect template-parameter usage would affect variance, auto traits, or drop checking.
- raw pointer signatures rely on caller-side lifetime, nullability, and aliasing discipline.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
