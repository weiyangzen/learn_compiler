# Research: sources/rust/tests/rustdoc-html/extern/external-cross.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/external-cross.rs` is a small Rust crate or auxiliary crate named by `external-cross` with 11 source lines and 4 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="host"]`.
Public surface under test: `re-export external_cross::NeedMoreDocs`.
Rustdoc-test directives: aux-build:external-cross.rs=1, has=2, ignore-cross-compile=1.
Representative checks: `//@ aux-build:external-cross.rs`; `//@ ignore-cross-compile`; `//@ has host/struct.NeedMoreDocs.html`; `//@ has - '//h2' 'Cross-crate imported docs'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:external-cross.rs`
- `//@ ignore-cross-compile`
- `extern crate external_cross`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-build:external-cross.rs` 1, `has` 2, `ignore-cross-compile` 1.
Observed generated pages include: `host/struct.NeedMoreDocs.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
