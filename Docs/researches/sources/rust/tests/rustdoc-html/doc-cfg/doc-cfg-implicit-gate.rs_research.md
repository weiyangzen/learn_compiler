# Research: sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-implicit-gate.rs

## Purpose
- Rustdoc HTML regression fixture focused on `doc-cfg-implicit-gate`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-implicit-gate.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 8 source lines.

## Important APIs/Data Structures
- `struct Worricow`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(doc_cfg)]`
- attribute `#[crate_name = "xenogenous"]`
- attribute `#[cfg(feature = "worricow")]`
- test directive `//@ compile-flags:--cfg feature="worricow"`
- test directive `//@ has 'xenogenous/struct.Worricow.html'`
- test directive `//@ count - '//*[@class="stab portability"]' 1`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `doc-cfg`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ compile-flags:--cfg feature="worricow"`
- directive `//@ has 'xenogenous/struct.Worricow.html'`
- directive `//@ count - '//*[@class="stab portability"]' 1`
