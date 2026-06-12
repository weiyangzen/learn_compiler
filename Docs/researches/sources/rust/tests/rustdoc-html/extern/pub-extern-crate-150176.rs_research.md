# Research: sources/rust/tests/rustdoc-html/extern/pub-extern-crate-150176.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/pub-extern-crate-150176.rs` is a small Rust crate or auxiliary crate named by `pub-extern-crate-150176` with 10 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: A refactor had left us missing the closing tags, / ensure that they are present. / https://github.com/rust-lang/rust/issues/150176.

## Important APIs/Data Structures

Public surface under test: `extern crate inner`.
Rustdoc-test directives: aux-build:pub-extern-crate.rs=1, has=1, hasraw=1.
Representative checks: `//@ aux-build:pub-extern-crate.rs`; `//@ has pub_extern_crate_150176/index.html`; `//@ hasraw - '<dt><code>pub extern crate inner;</code></dt>'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:pub-extern-crate.rs`
- `extern crate inner`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-build:pub-extern-crate.rs` 1, `has` 1, `hasraw` 1.
Observed generated pages include: `pub_extern_crate_150176/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
