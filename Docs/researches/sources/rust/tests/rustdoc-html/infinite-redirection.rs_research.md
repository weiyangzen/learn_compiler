# Research: sources/rust/tests/rustdoc-html/infinite-redirection.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/infinite-redirection.rs` is a small Rust crate or auxiliary crate named by `infinite-redirection` with 30 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that there is no "infinite redirection" file generated (a / file which redirects to itself). / We check it's not a redirection file. / And that the link in the module is targeting it..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#[doc(hidden)]`.
Public surface under test: `struct ActionRowBuilder`, `module builders`, `re-export super::action_row::ActionRowBuilder`, `re-export auto::*`, `re-export crate::auto::builders::*`.
Rustdoc-test directives: has=4.
Representative checks: `//@ has 'foo/builders/struct.ActionRowBuilder.html'`; `//@ has - '//*[@id="synthetic-implementations"]' 'Auto Trait Implementations'`; `//@ has 'foo/builders/index.html'`; `//@ has - '//a[@href="struct.ActionRowBuilder.html"]' 'ActionRowBuilder'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 4.
Observed generated pages include: `foo/builders/struct.ActionRowBuilder.html`, `foo/builders/index.html`, `struct.ActionRowBuilder.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
