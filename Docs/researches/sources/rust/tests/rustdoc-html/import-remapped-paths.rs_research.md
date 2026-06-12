# Research: sources/rust/tests/rustdoc-html/import-remapped-paths.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/import-remapped-paths.rs` is a small Rust crate or auxiliary crate named by `import-remapped-paths` with 20 source lines and 5 rustdoc test directives.

Source comments/doc comments identify the local concern as: This is a regression for `--remap-path-prefix` in an auxiliary dependency. / We want to make sure that we can still have the "Source" links to the dependency / even if its paths are remapped. / See also rust-lang/rust#150100.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `re-export remapped_paths::MyStruct`.
Rustdoc-test directives: aux-build:remapped-paths.rs=1, build-aux-docs=1, has=3.
Representative checks: `//@ aux-build:remapped-paths.rs`; `//@ build-aux-docs`; `//@ has foo/struct.MyStruct.html`; `//@ has - '//a[@href="../src/remapped_paths/remapped-paths.rs.html#3"]' 'Source'`; `//@ has - '//a[@href="../src/remapped_paths/remapped-paths.rs.html#8"]' 'Source'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:remapped-paths.rs`
- `extern crate remapped_paths`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `aux-build:remapped-paths.rs` 1, `build-aux-docs` 1, `has` 3.
Observed generated pages include: `foo/struct.MyStruct.html`, `../src/remapped_paths/remapped-paths.rs.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
