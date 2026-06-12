# Research: sources/rust-clippy/tests/ui/never_loop.rs

## Purpose

`sources/rust-clippy/tests/ui/never_loop.rs` is a Rust Clippy UI test for loops that cannot execute more than once. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `never_loop` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: loops that cannot execute more than once; focus area: loop exits, breaks, returns, iterator reductions, and nested control flow.
- Lint configuration references: `clippy::eq_op, clippy::single_match, clippy::while_immutable_condition, clippy::never_loop, clippy::unused_unit, clippy::diverging_sub_expression, clippy::short_circuit_statement`.
- Local declarations: fn items: test1, test2, test3, test4, test5, test6, test7, test8, test9, test10 and 30 more; struct items: expression, Foo.
- Compiletest directives: `no-rustfix`.
- Embedded intent/regression comments include: `Issue #1991: the outer loop should not warn.`, `Issue #4058: `continue` in `break` expression`, `Issue #9001: `continue` in struct expression fields`, `Issue #9356: `continue` in else branch of let..else`, `Issue #9831: unconditional break to internal labeled block`, `Issue 10304: code after break from block was not considered`, and 2 more.
- Special coverage signals: nightly feature gates, non-rustfix or unfixable diagnostics, lint expectation attributes, unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior; loop constructs exercise break/continue and reachability paths; if/else branches cover positive and negative simplification cases; match expressions cover pattern-sensitive lint behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real never loop cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::arch::asm.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors unsafe blocks and raw operations should not be rewritten past semantic boundaries embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 544-line UI fixture under Clippy emits the expected `never_loop`-related diagnostics at 30 inline marker(s). Allow attributes (1) suppress neighboring lints so this file remains focused on its target behavior. Expectation attributes (1) also verify that lint-level expectation handling remains compatible with this case. Additional build signals come from nightly feature gates, non-rustfix or unfixable diagnostics, lint expectation attributes, unsafe-code coverage.
