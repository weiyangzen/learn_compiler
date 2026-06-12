# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/accessors.rs

## Purpose
Generated rust expectation for bindgen's field accessor comments, safe/unsafe mutability modes, and generated getter methods.

## Important APIs/Data Structures
Generated symbols include structs `SomeAccessors`, `AllAccessors`, `AllUnsafeAccessors`, `ContradictAccessors`, `Replaced`, `Wrapper`, unions none, type aliases none, functions `get_mBothAccessors`, `get_mBothAccessors_mut`, `get_mImmutableAccessor`, `get_mAlsoBothAccessors`, `get_mAlsoBothAccessors_mut`, `get_mAccessor`, `get_mAccessor_mut`, `get_mReplaced`, `get_mReplaced_mut`, constants none, and modules none. The file contains 26 layout assertion expressions.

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
