# Research: sources/rust/tests/rustdoc-html/extern/unused-extern-crate.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/unused-extern-crate.rs` is a small Rust crate or auxiliary crate named by `unused-extern-crate` with 3 source lines and 2 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: aux-crate:panic_item=panic-item.rs=1, has=1.
Representative checks: `//@ aux-crate:panic_item=panic-item.rs`; `//@ has unused_extern_crate/index.html`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `//@ aux-crate:panic_item=panic-item.rs`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-crate:panic_item=panic-item.rs` 1, `has` 1.
Observed generated pages include: `unused_extern_crate/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
