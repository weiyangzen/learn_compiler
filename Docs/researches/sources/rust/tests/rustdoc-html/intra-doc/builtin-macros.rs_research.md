# Research: sources/rust/tests/rustdoc-html/intra-doc/builtin-macros.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/builtin-macros.rs` is a small Rust crate or auxiliary crate named by `builtin-macros` with 4 source lines and 2 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: has=2.
Representative checks: `//@ has builtin_macros/index.html`; `//@ has - '//a/@href' '{{channel}}/core/macro.cfg.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 2.
Observed generated pages include: `builtin_macros/index.html`, `/core/macro.cfg.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
