# Research: sources/rust/tests/rustdoc-html/doc-auto-cfg.rs

## Purpose
- Rustdoc HTML regression fixture focused on `doc-auto-cfg`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/doc-auto-cfg.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 35 source lines.

## Important APIs/Data Structures
- `fn foo`
- `fn bar`
- `fn appear_1`
- `fn appear_2`
- `fn appear_3`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(doc_cfg)]`
- attribute `#[crate_name = "foo"]`
- attribute `#[cfg(not(meowmeow))]`
- attribute `#[cfg(any(meowmeow, test, doc, doctest))]`
- test directive `//@ has foo/fn.foo.html`
- test directive `//@ has - '//*[@class="item-info"]/*[@class="stab portability"]' 'non-meowmeow'`
- test directive `//@ has foo/fn.bar.html`
- test directive `//@ has - '//*[@class="item-info"]/*[@class="stab portability"]' 'meowmeow'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `doc-auto-cfg.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 18 compiletest/rustdoc directives
- directive `//@ has foo/fn.foo.html`
- directive `//@ has - '//*[@class="item-info"]/*[@class="stab portability"]' 'non-meowmeow'`
- directive `//@ has foo/fn.bar.html`
- directive `//@ has - '//*[@class="item-info"]/*[@class="stab portability"]' 'meowmeow'`
- directive `//@ !has - '//*[@class="item-info"]/*[@class="stab portability"]' 'test'`
- directive `//@ !has - '//*[@class="item-info"]/*[@class="stab portability"]' 'doc'`
- directive `//@ !has - '//*[@class="item-info"]/*[@class="stab portability"]' 'doctest'`
