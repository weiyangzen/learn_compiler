# Research: sources/rust/src/tools/clippy/tests/ui/never_loop.rs

## Purpose

This is a Clippy UI test for `eq_op` (`eq_op` lint behavior); `single_match` (`single_match` lint behavior); `while_immutable_condition` (`while_immutable_condition` lint behavior); `diverging_sub_expression` (`diverging_sub_expression` lint behavior); `short_circuit_statement` (`short_circuit_statement` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 30 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `eq_op`, `single_match`, `while_immutable_condition`, `diverging_sub_expression`, `short_circuit_statement`. Functions and methods exercised: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `test8`, `test9`, `test10`, `test11`, `test12`, `test13`, `test14`, `test15`, `test16`, plus 24 more. Local data types and modules: structs `expression`, `Foo`; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface. Macros appearing in the fixture include `println`, `panic`, `unimplemented`, `todo`, `asm`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `match`, `for`, `while`, `loop`, `return`, `break`, `continue`, `?`, and the test relies on compiletest comparing 30 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::arch::asm`. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `feature(try_blocks)`, `expect(clippy::eq_op, clippy::single_match, clippy::while_immutable_condition)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `eq_op`, `single_match`, `while_immutable_condition`, `diverging_sub_expression`, `short_circuit_statement` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `eq_op`, `single_match`, `while_immutable_condition`, `diverging_sub_expression`, `short_circuit_statement`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 30 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 30.
