# Research: sources/rust/tests/rustdoc-html/intra-doc/email-address.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/email-address.rs` is a small Rust crate or auxiliary crate named by `email-address` with 11 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: Email me at <hello@example.com>. / Email me at <hello-world@example.com>. / Email me at <hello@localhost>. / Email me at <prim@i32>..

## Important APIs/Data Structures

Crate/item attributes: `#![forbid(rustdoc::broken_intra_doc_links)]`.
Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: has=4.
Representative checks: `//@ has email_address/index.html '//a[@href="mailto:hello@example.com"]' 'hello@example.com'`; `//@ has email_address/index.html '//a[@href="mailto:hello-world@example.com"]' 'hello-world@example.com'`; `//@ has email_address/index.html '//a[@href="mailto:hello@localhost"]' 'hello@localhost'`; `//@ has email_address/index.html '//a[@href="mailto:prim@i32"]' 'prim@i32'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 4.
Observed generated pages include: `email_address/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
