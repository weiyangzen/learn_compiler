# Research: sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-hide.rs

## Purpose
- Rustdoc HTML regression fixture focused on `doc-cfg-hide`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-hide.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 32 source lines.

## Important APIs/Data Structures
- `struct Solecism`
- `struct Scribacious`
- `struct Hyperdulia`
- `struct Oystercatcher`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "oud"]`
- attribute `#[feature(doc_cfg)]`
- attribute `#[doc(auto_cfg(hide(feature = "solecism")))]`
- attribute `#[cfg(feature = "solecism")]`
- test directive `//@ has 'oud/struct.Solecism.html'`
- test directive `//@ count - '//*[@class="stab portability"]' 0`
- test directive `//@ compile-flags:--cfg feature="solecism"`
- test directive `//@ has 'oud/struct.Scribacious.html'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `doc-cfg`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 14 compiletest/rustdoc directives
- directive `//@ has 'oud/struct.Solecism.html'`
- directive `//@ count - '//*[@class="stab portability"]' 0`
- directive `//@ compile-flags:--cfg feature="solecism"`
- directive `//@ has 'oud/struct.Scribacious.html'`
- directive `//@ count - '//*[@class="stab portability"]' 1`
- directive `//@ matches - '//*[@class="stab portability"]' 'crate feature solecism'`
- directive `//@ has 'oud/struct.Hyperdulia.html'`
