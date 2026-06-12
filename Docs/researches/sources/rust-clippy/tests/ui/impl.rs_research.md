# Research: sources/rust-clippy/tests/ui/impl.rs

## Purpose
This UI test exercises `clippy::extra_unused_lifetimes`, `clippy::multiple_inherent_impl` coverage for impl scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::extra_unused_lifetimes, clippy::multiple_inherent_impl
- Functions: first, second, lifetimed, other, third, fmt, f1, f2, f3, make_one, make_two, debug_fn
- Structs: MyStruct, WithArgs, Allowed, AllowedImpl, OneAllowedImpl, ExpectedFulfilled, OneExpected, Lifetime, Generic, GenericWithBounds
- Impl blocks: MyStruct, super::MyStruct, fmt::Debug for MyStruct, WithArgs<u32>, WithArgs<u64>, Allowed, AllowedImpl, OneAllowedImpl
- API families used: format!/println!/write! family, collection APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(dead_code, clippy::extra_unused_lifetimes)]; #![warn(clippy::multiple_inherent_impl)]
- Imports: std::fmt; std::fmt::Debug

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::extra_unused_lifetimes, clippy::multiple_inherent_impl, allowing the harness to run the focused scenario without external setup.
- Module declarations such as submod define local integration boundaries for item ordering and name resolution.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 145 lines, 2505 bytes.
- Lint levels are declared with crate attributes, including #![allow(dead_code, clippy::extra_unused_lifetimes)]; #![warn(clippy::multiple_inherent_impl)].
- Inline comments mark expected behavior, including: issue #5772; Ok, the struct is allowed to have multiple impls.; Ok, the first block is skipped by this lint.; issue #8714.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
