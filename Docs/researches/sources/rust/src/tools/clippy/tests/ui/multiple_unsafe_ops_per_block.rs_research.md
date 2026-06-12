# Research: sources/rust/src/tools/clippy/tests/ui/multiple_unsafe_ops_per_block.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `multiple_unsafe_ops_per_block` lint through focused positive and negative UI cases for multiple unsafe ops per block behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/multiple_unsafe_ops_per_block.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 449 lines and 24 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `multiple_unsafe_ops_per_block`, `unnecessary_operation`, `unnecessary_literal_unwrap`.
- Crate attributes/directives: `expect( dropping_copy_types, clippy::unnecessary_operation, clippy::unnecessary_literal_unwrap ); warn(clippy::multiple_unsafe_ops_per_block)`.
- Local definitions: struct `Sample`, struct `X`, struct `T`, struct `S`, trait `X`, union `U`, union `V`, union `Z`, union `W`, fn `raw_ptr`, fn `not_very_safe`, fn `test1`, fn `test2`, fn `test3`, fn `test_all`, fn `correct1`, fn `correct2`, fn `correct3`, and 26 more.
- Notable APIs and syntax under test: `repeat`, `assert!`, `todo!`, `min`, `unsafe`.

## Control Flow
- Execution is organized around fn `raw_ptr`, fn `not_very_safe`, fn `test1`, fn `test2`, fn `test3`, fn `test_all`, fn `correct1`, fn `correct2`, fn `correct3`, fn `with_adjustment` and 20 more functions.
- Local types (struct `Sample`, struct `X`, struct `T`, struct `S`, trait `X`, union `U`, union `V`, union `Z`, union `W`, macro `twice` and 4 more) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `24` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: proc_macros, proc_macros::external, core::arch::asm.
- depends on compiletest auxiliary crates: //@aux-build:proc_macros.rs.
- Compiletest directives present in the file: `//@needs-asm-support` | `//@aux-build:proc_macros.rs`.

## Integration Points
- Integrated as a Clippy UI fixture for `multiple_unsafe_ops_per_block`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/multiple_unsafe_ops_per_block.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Unsafe blocks and transmute examples are intentional; simplification can change the lint boundary being tested.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- The primary build signal is the Clippy UI comparison for `multiple_unsafe_ops_per_block` diagnostics at 24 annotated location(s).
