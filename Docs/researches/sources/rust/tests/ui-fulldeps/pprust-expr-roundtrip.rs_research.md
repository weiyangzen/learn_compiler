# Research: sources/rust/tests/ui-fulldeps/pprust-expr-roundtrip.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on pprust expr roundtrip. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. The file contains 5 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustc_private`.

## Important APIs and Data Structures
Primary declared Rust items are `fn expr`, `fn make_x`, `fn iter_exprs`, `fn _decl`, `fn _decl_span`, `fn _arg_span`, `struct RemoveParens`, `impl MutVisitor`, `fn visit_expr`, `struct AddParens`, `fn main`, `fn run`.
Attributes shape the test surface: `#![feature(rustc_private)`, `#[allow(unused_extern_crates)`.
Representative first code token: `extern crate rustc_ast;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn expr`, `fn make_x`, `fn iter_exprs`, `fn _decl`, `fn _decl_span`, `fn _arg_span`, `struct RemoveParens`, `impl MutVisitor`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `aux-crate: parser=parser.rs`. Rust dependencies/imports visible in the source include `extern crate rustc_ast;`, `extern crate rustc_ast_pretty;`, `extern crate rustc_parse;`, `extern crate rustc_session;`, `extern crate rustc_span;`, `extern crate thin_vec;`, `extern crate rustc_driver;`, `use parser::parse_expr;`, plus 4 more. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Edition-specific parser behavior can change the expected AST or warning set. Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `run-pass`, `ignore-cross-compile`, `aux-crate: parser=parser.rs`, `edition: 2021`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`, `#[allow(unused_extern_crates)`. The file has 251 lines, giving a compact UI-test surface for golden-output review.
