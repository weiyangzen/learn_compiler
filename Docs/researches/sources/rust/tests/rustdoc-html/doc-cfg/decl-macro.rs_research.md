# Research: sources/rust/tests/rustdoc-html/doc-cfg/decl-macro.rs

## Purpose
- Rustdoc HTML regression fixture focused on `decl-macro`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/doc-cfg/decl-macro.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 68 source lines.

## Important APIs/Data Structures
- `mod routing`
- `macro_rules! vpath`
- `mod manual`
- `macro_rules! manual_macro`
- `mod outer`
- `mod inner`
- `macro_rules! nested_macro`
- `mod auto_cfg_disabled`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- attribute `#[feature(doc_cfg)]`
- attribute `#[cfg(feature = "routing")]`
- attribute `#[doc(cfg(feature = "manual"))]`
- test directive `//@ compile-flags: --cfg feature="routing"`
- test directive `//@ has 'foo/macro.vpath.html' '//*[@class="stab portability"]' 'Available on crate feature routing only.'`
- test directive `//@ has 'foo/macro.manual_macro.html' '//*[@class="stab portability"]' 'Available on crate feature manual only.'`
- test directive `//@ has 'foo/macro.nested_macro.html' '//*[@class="stab portability"]' 'Available on crate features outer and routing only.'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `doc-cfg`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 7 compiletest/rustdoc directives
- directive `//@ compile-flags: --cfg feature="routing"`
- directive `//@ has 'foo/macro.vpath.html' '//*[@class="stab portability"]' 'Available on crate feature routing only.'`
- directive `//@ has 'foo/macro.manual_macro.html' '//*[@class="stab portability"]' 'Available on crate feature manual only.'`
- directive `//@ has 'foo/macro.nested_macro.html' '//*[@class="stab portability"]' 'Available on crate features outer and routing only.'`
- directive `//@ count 'foo/macro.no_auto_cfg_macro.html' '//*[@class="stab portability"]' 0`
- directive `//@ count 'foo/macro.hidden_cfg_macro.html' '//*[@class="stab portability"]' 0`
- directive `//@ has 'foo/macro.shown_cfg_macro.html' '//*[@class="stab portability"]' 'Available on crate feature routing only.'`
