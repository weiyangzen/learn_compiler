# Research: sources/rustfmt/tests/source/imports/imports.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-normalize_comments: true`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `test`; modules: `Foo`, `Foo2`; macros: `comment!`; imports: `rustc_ast::ast::{ItemForeignMod, ItemImpl, ItemMac, ItemMod, ItemStatic, ItemDefaultImpl}`, `exceedingly::looooooooooooooooooooooooooooooooooooooooooooooooooooooooooong::import::path::{ItemA, ItemB}`, `exceedingly::loooooooooooooooooooooooooooooooooooooooooooooooooooooooong::import::path::{ItemA, ItemB}`, `list::{ // Some item SomeItem /* Comment */, /* Another item */ AnotherItem /* Another Comment */, // Last Item LastItem }`, `test::{ Other /* C */ , /* A */ self /* B */ }`, `rustc_ast::{self}`, and 39 more; attributes: `cfg(unix)`, `macro_use`, `rustfmt::skip`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust use-tree syntax, Rust module syntax, conditional compilation attributes, comment and doc-comment rewriting, unresolved crate paths used as syntax fixtures. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, documentation comments, imports, modules, method chains, attributes, cfg gates.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments; changing cfg-gated item association; changing import grouping or comment ownership.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-normalize_comments: true`
