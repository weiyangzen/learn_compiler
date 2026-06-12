# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/template-param-usage-10.rs

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/expectations/tests/template-param-usage-10.rs` is a generated Rust expectation snapshot in the rust-bindgen test corpus. It focuses on template parameter reachability and PhantomData propagation. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: DoublyIndirectUsage<T, U>, DoublyIndirectUsage_IndirectUsage<T, U>.
- type aliases: DoublyIndirectUsage_Aliased, DoublyIndirectUsage_Typedefed.
- Data/layout signals: 7 public fields including _phantom_0, _phantom_1, doubly_indirect, member, another.
- Data/layout signals: repr attributes C.
- Data/layout signals: derives Debug, Copy, Clone.
- Data/layout signals: PhantomData markers for unused or indirect template parameters.
- Data/layout signals: UnsafeCell in phantom markers to encode invariance.
- Scale: 37 line(s), with extracted counts of 2 struct/class item(s), 0 union item(s), 2 alias/typedef item(s), 0 function item(s), and 7 field/member occurrence(s).

## Control flow
- Default implementations allocate MaybeUninit, zero bytes with ptr::write_bytes, then assume_init.
- trait impls include Default for DoublyIndirectUsage_IndirectUsage, Default for DoublyIndirectUsage.
- unsafe blocks are localized around raw pointer, union, or FFI operations.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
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
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- As an expectation snapshot, this file is validated when bindgen regenerates bindings for its paired test header and diffs the generated Rust.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
