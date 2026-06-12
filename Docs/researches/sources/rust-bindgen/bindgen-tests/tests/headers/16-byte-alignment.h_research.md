# Research: sources/rust-bindgen/bindgen-tests/tests/headers/16-byte-alignment.h

## Purpose
`sources/rust-bindgen/bindgen-tests/tests/headers/16-byte-alignment.h` is a C/C++ header fixture in the rust-bindgen test corpus. It focuses on input-header coverage for bindgen regression tests. The file is intentionally narrow: it records the declarations and layout signals that bindgen must preserve for this regression area. In this subset it should be read as a contract between the source fixture and the generated Rust expectation, not as application logic.

## Important APIs/data structures
- structs: rte_ipv4_tuple, rte_ipv6_tuple.
- unions: rte_thash_tuple.
- typedefs: uint8_t, uint16_t, uint32_t.
- Data/layout signals: fields/members including src_addr, dst_addr, dport, sport, sctp_tag.
- Data/layout signals: bindgen flags: --with-derive-hash --with-derive-partialeq --with-derive-eq.
- Scale: 35 line(s), with extracted counts of 4 struct/class item(s), 1 union item(s), 3 alias/typedef item(s), 0 function item(s), and 10 field/member occurrence(s).

## Control flow
- The file is declarative header input; behavior enters through bindgen parsing and generated Rust comparisons.
- The normal test flow is: parse the fixture or snapshot, generate or compile Rust bindings, and compare layout/signature output against this checked-in expectation.

## Dependencies
- test harness consumes bindgen-flags comments.
- compiler-specific attributes.
- Depends operationally on clang/libclang parsing behavior and on Rust compiler layout/type-checking for generated expectation files.

## Integration points
- Lives under `bindgen-tests/tests/headers`, so it integrates as parser input for one or more expectation snapshots.
- Comments such as `bindgen-flags` or `rustbindgen` annotations are consumed by the test harness or bindgen itself, not by ordinary C++ compilation alone.
- The header is a boundary between clang AST interpretation and bindgen Rust emission.

## Risks
- unions require layout-compatible overlapping storage in generated Rust.
- field order, padding, and access control affect generated layout and accessor shape.
- Because this is regression-test material, seemingly cosmetic ordering, naming, derive, or formatting changes can indicate a meaningful generator behavior change.

## Test/build signals
- This header is an input fixture; the primary signal is the generated expectation Rust produced from it by the bindgen test harness.
- The leading bindgen-flags comment is part of the test contract and changes parser options or generated raw lines.
- A useful local signal is successful Rust type-checking of the expectation file under the bindgen test harness; for headers, the signal is successful regeneration plus an unchanged or intentionally updated expectation snapshot.
