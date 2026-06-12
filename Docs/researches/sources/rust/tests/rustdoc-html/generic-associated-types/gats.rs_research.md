# Research: sources/rust/tests/rustdoc-html/generic-associated-types/gats.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/generic-associated-types/gats.rs` is a small Rust crate or auxiliary crate named by `gats` with 34 source lines and 8 rustdoc test directives.

Source comments/doc comments identify the local concern as: "fn next<'a>(&'a self) -> Self::Item<'a>".

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `struct Infinite`, `trait LendingIterator`.
Implementation blocks under test: `impl LendingIterator for ()`, `impl LendingIterator for Infinite<T>`.
Rustdoc-test directives: has=8.
Representative checks: `//@ has foo/trait.LendingIterator.html`; `//@ has - '//*[@id="associatedtype.Item"]//h4[@class="code-header"]' "type Item<'a> where Self: 'a"`; `//@ has - '//*[@id="tymethod.next"]//h4[@class="code-header"]' \`; `//@ has - '//*[@id="tymethod.next"]//h4[@class="code-header"]//a[@href="trait.LendingIterator.html#associatedtype.Item"]' \`; `//@ has foo/trait.LendingIterator.html`; `//@ has - '//*[@id="associatedtype.Item-1"]//h4[@class="code-header"]' "type Item<'a> = ()"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 8.
Observed generated pages include: `foo/trait.LendingIterator.html`, `trait.LendingIterator.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
