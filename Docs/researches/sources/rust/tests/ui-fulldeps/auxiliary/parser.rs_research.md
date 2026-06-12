# Research: sources/rust/tests/ui-fulldeps/auxiliary/parser.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on parser.
Key local themes: `rustc_private`.

## Important APIs and Data Structures
Primary declared Rust items are `fn parse_expr`, `struct Normalize`, `impl MutVisitor`, `fn visit_id`, `fn visit_span`, `fn visit_attribute`, `fn normalize_attr_token_stream`, `fn normalize_attr_token_tree`.
Attributes shape the test surface: `#![feature(rustc_private)`.
Representative first code token: `extern crate rustc_ast;`.

## Control Flow
Compiletest builds this file as an auxiliary crate before a dependent UI test uses it. The declared items (`fn parse_expr`, `struct Normalize`, `impl MutVisitor`, `fn visit_id`, `fn visit_span`, `fn visit_attribute`, `fn normalize_attr_token_stream`, `fn normalize_attr_token_tree`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
Rust dependencies/imports visible in the source include `extern crate rustc_ast;`, `extern crate rustc_driver;`, `extern crate rustc_errors;`, `extern crate rustc_parse;`, `extern crate rustc_session;`, `extern crate rustc_span;`, `use rustc_ast::ast::{AttrKind, Attribute, DUMMY_NODE_ID, Expr};`, `use rustc_ast::mut_visit::{self, MutVisitor};`, plus 4 more. Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability. As an auxiliary crate, its direct consumers are sibling tests that compile it before running their main rustdoc case.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(rustc_private)`. The file has 83 lines, giving a compact UI-test surface for golden-output review.
