# Research: sources/rust/tests/rustdoc-html/footnote-reference-ids.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/footnote-reference-ids.rs` is a small Rust crate or auxiliary crate named by `footnote-reference-ids` with 24 source lines and 9 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test ensures that multiple references to a single footnote and / corresponding back links work as expected. / # Footnote, references and back links / Single: [^a]. / Double: [^b] [^b]..

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: has=9.
Representative checks: `//@ has 'foo/index.html'`; `//@ has - '//*[@class="docblock"]/p/sup[@id="fnref1"]/a[@href="#fn1"]' '1'`; `//@ has - '//*[@class="docblock"]/p/sup[@id="fnref2"]/a[@href="#fn2"]' '2'`; `//@ has - '//*[@class="docblock"]/p/sup[@id="fnref2-2"]/a[@href="#fn2"]' '2'`; `//@ has - '//li[@id="fn1"]/p' 'meow'`; `//@ has - '//li[@id="fn1"]/p/a[@href="#fnref1"]' '↩'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `has` 9.
Observed generated pages include: `foo/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
