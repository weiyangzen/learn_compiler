# Research: sources/rust/tests/rustdoc-html/inline_cross/const-fn-27362.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/const-fn-27362.rs` is a small Rust crate or auxiliary crate named by `const-fn-27362` with 14 source lines and 5 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/27362.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_27362"]`.
Public surface under test: `constant fn`, `constant unsafe`, `re-export issue_27362_aux::*`.
Rustdoc-test directives: aux-build:issue-27362-aux.rs=1, ignore-cross-compile=1, matches=3.
Representative checks: `//@ aux-build:issue-27362-aux.rs`; `//@ ignore-cross-compile`; `//@ matches issue_27362/fn.foo.html '//pre' "pub const fn foo()"`; `//@ matches issue_27362/fn.bar.html '//pre' "pub const unsafe fn bar()"`; `//@ matches issue_27362/struct.Foo.html '//h4[@class="code-header"]' "const unsafe fn baz()"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:issue-27362-aux.rs`
- `//@ ignore-cross-compile`
- `extern crate issue_27362_aux`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-build:issue-27362-aux.rs` 1, `ignore-cross-compile` 1, `matches` 3.
Observed generated pages include: `issue_27362/fn.foo.html`, `issue_27362/fn.bar.html`, `issue_27362/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
