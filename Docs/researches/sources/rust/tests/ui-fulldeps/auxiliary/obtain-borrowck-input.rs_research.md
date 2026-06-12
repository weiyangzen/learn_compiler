# Research: sources/rust/tests/ui-fulldeps/auxiliary/obtain-borrowck-input.rs

## Purpose
This source is a full-dependency compiler UI coverage using rustc internals test focused on obtain borrowck input.
Key local themes: `borrowck`.

## Important APIs and Data Structures
Primary declared Rust items are `trait X`, `fn provided`, `fn required`, `struct Bar`, `impl Bar`, `fn new`, `impl X`, `fn foo`, `fn with_nested_body`, `fn main`.
Attributes shape the test surface: `#![allow(dead_code)`.
Representative first code token: `trait X {`.

## Control Flow
Compiletest builds this file as an auxiliary crate before a dependent UI test uses it. The declared items (`trait X`, `fn provided`, `fn required`, `struct Bar`, `impl Bar`, `fn new`, `impl X`, `fn foo`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
Because it is under `ui-fulldeps`, it may link against compiler crates and is sensitive to staged rustc-dev availability. As an auxiliary crate, its direct consumers are sibling tests that compile it before running their main rustdoc case.

## Integration Points
Integration points are compiletest full-deps mode, rustc_driver/rustc_interface integration, and internal crate APIs.

## Risks
Use of internal compiler crates makes the test sensitive to rustc crate API moves and bootstrap configuration.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![allow(dead_code)`. The file has 38 lines, giving a compact UI-test surface for golden-output review.
