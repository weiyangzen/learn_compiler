# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/allowlist-namespaces.rs

## Purpose
This expectation snapshot verifies that bindgen preserves a requested allowlisted item across nested C++ namespaces. The generated Rust keeps a `root::outer::inner::Helper` type and the `root::outer::Test` type that refers to it, while omitting unrelated bindings.

## Important APIs/data structures
The public API is a nested module tree: `root`, `root::outer`, and `root::outer::inner`. `Helper` is a one-byte addressable placeholder struct with `_address: u8`. `Test` is a `#[repr(C)]` struct with a single field `helper: root::outer::inner::Helper`.

## Control flow
There is no runtime control flow. The only executable-like logic is in compile-time layout assertion blocks that validate size, alignment, and the `Test::helper` offset.

## Dependencies
The file depends only on Rust standard library layout functions and `offset_of!`. Internal module imports (`use self::super...::root`) make fully qualified namespace paths resolve inside generated modules.

## Integration points
This file integrates with bindgen's expectation testing as a golden output for allowlist namespace behavior.

## Risks
Namespace path rewriting is fragile: missing `root` imports or incorrect module nesting would break type references. Layout assertions also depend on the generated address byte for empty C++ classes.

## Test/build signals
Successful compilation confirms `Helper` size/alignment of 1 and `Test` size/alignment of 1 with `helper` at offset 0.
