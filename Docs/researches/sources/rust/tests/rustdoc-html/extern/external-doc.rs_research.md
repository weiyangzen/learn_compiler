# Research: sources/rust/tests/rustdoc-html/extern/external-doc.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/external-doc.rs` is a small Rust crate or auxiliary crate named by `external-doc` with 15 source lines and 5 rustdoc test directives.

Source comments/doc comments identify the local concern as: ## Inline Docs / ## Inline Docs.

## Important APIs/Data Structures

Crate/item attributes: `#[doc = include_str!("auxiliary/external-doc.md")]`, `#[doc = include_str!(concat!(dir!(), "/external-doc.md"))]`.
Public surface under test: `struct IncludeStrDocs`, `struct EagerExpansion`, `macro dir`.
Rustdoc-test directives: has=5.
Representative checks: `//@ has external_doc/struct.IncludeStrDocs.html`; `//@ has - '//h2' 'External Docs'`; `//@ has - '//h3' 'Inline Docs'`; `//@ has external_doc/struct.EagerExpansion.html`; `//@ has - '//h2' 'External Docs'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `has` 5.
Observed generated pages include: `external_doc/struct.IncludeStrDocs.html`, `external_doc/struct.EagerExpansion.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
