# Research: sources/rust-clippy/tests/ui/no_mangle_with_rust_abi_2021.rs

## Purpose

`sources/rust-clippy/tests/ui/no_mangle_with_rust_abi_2021.rs` is a Rust Clippy UI test for `#[no_mangle]` items using Rust ABI. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `no_mangle_with_rust_abi` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: `#[no_mangle]` items using Rust ABI; focus area: extern ABI declarations and edition-specific unsafe-attribute syntax.
- Lint configuration references: `clippy::no_mangle_with_rust_abi`.
- Local declarations: fn items: rust_abi_fn_one, rust_abi_fn_two, rust_abi_fn_three, rust_abi_fn_four, rust_abi_multiline_function_really_long_name_to_overflow_args_to_multiple_lines, rust_abi_fn_explicit_opt_in, rust_abi_fn_again, c_abi_fn, c_abi_fn_again, c_abi_in_block and 1 more.
- Compiletest directives: `edition:2021`, `no-rustfix: overlapping suggestions`.
- Embedded intent/regression comments include: `Edition 2024 requires the use of #[unsafe(no_mangle)]`, `This function shouldn't be called unless the horsemen are ready`.
- Special coverage signals: non-rustfix or unfixable diagnostics, edition-specific behavior, unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real no mangle with rust abi cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

only Rust prelude and compiletest harness support.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors unsafe blocks and raw operations should not be rewritten past semantic boundaries

## Test and Build Signals

Success signal: compiling this 57-line UI fixture under Clippy emits the expected `no_mangle_with_rust_abi`-related diagnostics at 5 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from non-rustfix or unfixable diagnostics, edition-specific behavior, unsafe-code coverage.
