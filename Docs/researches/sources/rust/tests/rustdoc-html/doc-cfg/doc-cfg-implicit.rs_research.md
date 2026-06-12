# Research: sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-implicit.rs

## Purpose
- Rustdoc HTML regression fixture focused on `doc-cfg-implicit`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-implicit.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 31 source lines.

## Important APIs/Data Structures
- `struct Disorbed`
- `struct Aesthesia`
- `struct Pliothermic`
- `struct Simillimum`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "funambulism"]`
- attribute `#[feature(doc_cfg)]`
- attribute `#[cfg(feature = "disorbed")]`
- attribute `#[doc(cfg(feature = "aesthesia"))]`
- test directive `//@ has 'funambulism/struct.Disorbed.html'`
- test directive `//@ count - '//*[@class="stab portability"]' 1`
- test directive `//@ matches - '//*[@class="stab portability"]' 'crate feature disorbed'`
- test directive `//@ compile-flags:--cfg feature="disorbed"`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `doc-cfg`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 15 compiletest/rustdoc directives
- directive `//@ has 'funambulism/struct.Disorbed.html'`
- directive `//@ count - '//*[@class="stab portability"]' 1`
- directive `//@ matches - '//*[@class="stab portability"]' 'crate feature disorbed'`
- directive `//@ compile-flags:--cfg feature="disorbed"`
- directive `//@ has 'funambulism/struct.Aesthesia.html'`
- directive `//@ matches - '//*[@class="stab portability"]' 'crate feature aesthesia'`
