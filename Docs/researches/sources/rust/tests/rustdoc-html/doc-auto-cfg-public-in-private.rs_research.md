# Research: sources/rust/tests/rustdoc-html/doc-auto-cfg-public-in-private.rs

## Purpose
- Rustdoc HTML regression fixture focused on `doc-auto-cfg-public-in-private`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/doc-auto-cfg-public-in-private.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 16 source lines.

## Important APIs/Data Structures
- `struct X`
- `fn foo`
- `fn bar`
- `impl X`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(doc_cfg)]`
- attribute `#[crate_name = "foo"]`
- attribute `#[cfg(not(feature = "blob"))]`
- test directive `//@ has 'foo/struct.X.html'`
- test directive `//@ has - '//*[@class="stab portability"]' 'Available on non-crate feature blob only.'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `doc-auto-cfg-public-in-private.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has 'foo/struct.X.html'`
- directive `//@ has - '//*[@class="stab portability"]' 'Available on non-crate feature blob only.'`
