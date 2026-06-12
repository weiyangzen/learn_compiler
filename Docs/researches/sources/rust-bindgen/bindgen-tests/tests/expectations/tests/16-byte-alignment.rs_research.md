# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/16-byte-alignment.rs

## Purpose
Generated rust expectation for c layout involving nested unions, ipv4/ipv6 tuple structures, and 16-byte aggregate alignment.

## Important APIs/Data Structures
Generated symbols include structs `rte_ipv4_tuple`, `rte_ipv4_tuple__bindgen_ty_1__bindgen_ty_1`, `rte_ipv6_tuple`, `rte_ipv6_tuple__bindgen_ty_1__bindgen_ty_1`, unions `rte_ipv4_tuple__bindgen_ty_1`, `rte_ipv6_tuple__bindgen_ty_1`, `rte_thash_tuple`, type aliases none, functions none, constants none, and modules none. The file contains 26 layout assertion expressions.

## Control Flow
The file is compiled by the expectation crate as generated Rust. `repr(C)` items, extern blocks, impl methods, and const layout assertions are checked by rustc during `cargo test`; some tests also rely on target cfg gates.

## Dependencies
Depends on Rust's FFI, layout, module, and const-evaluation semantics plus the expectation crate's permissive lint configuration.

## Integration Points
Integrated by `bindgen-tests/tests/expectations` and its CI job to catch changes in bindgen output.

## Risks
Because this is generated snapshot code, rustfmt is disabled and normal style expectations do not apply. ABI strings, link names, layout constants, accessor names, target cfgs, and generated allow attributes are all regression-sensitive.

## Test/Build Signals
`cd bindgen-tests/tests/expectations && cargo test` should compile this expectation; compile errors indicate generated-output drift or platform-specific ABI mismatch.
