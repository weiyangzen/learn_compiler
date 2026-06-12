# Research: sources/rust/tests/rustdoc-html/cfg-bool.rs

## Purpose
- Rustdoc HTML regression fixture focused on `cfg-bool`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/cfg-bool.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 17 source lines.

## Important APIs/Data Structures
- `fn foo`
- `fn bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(doc_cfg)]`
- attribute `#[crate_name = "foo"]`
- attribute `#[doc(cfg(false))]`
- attribute `#[doc(cfg(true))]`
- test directive `//@ has 'foo/index.html'`
- test directive `//@ has - '//*[@class="stab portability"]/@title' 'Available nowhere'`
- test directive `//@ count 'foo/fn.foo.html' '//*[@class="stab portability"]' 1`
- test directive `//@ has 'foo/fn.foo.html' '//*[@class="stab portability"]' 'Available nowhere'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `cfg-bool.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 5 compiletest/rustdoc directives
- directive `//@ has 'foo/index.html'`
- directive `//@ has - '//*[@class="stab portability"]/@title' 'Available nowhere'`
- directive `//@ count 'foo/fn.foo.html' '//*[@class="stab portability"]' 1`
- directive `//@ has 'foo/fn.foo.html' '//*[@class="stab portability"]' 'Available nowhere'`
- directive `//@ count 'foo/fn.bar.html' '//*[@class="stab portability"]' 0`
