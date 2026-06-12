# Research: sources/rust/tests/rustdoc-html/default-theme.rs

## Purpose
- Rustdoc HTML regression fixture focused on `default-theme`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/default-theme.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 7 source lines.

## Important APIs/Data Structures
- `fn whatever`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- test directive `//@ compile-flags: --default-theme ayu`
- test directive `//@ has default_theme/index.html`
- test directive `//@ has - '//script[@id="default-settings"]/@data-theme' 'ayu'`
- test directive `//@ has - '//script[@id="default-settings"]/@data-use_system_theme' 'false'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `default-theme.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 4 compiletest/rustdoc directives
- directive `//@ compile-flags: --default-theme ayu`
- directive `//@ has default_theme/index.html`
- directive `//@ has - '//script[@id="default-settings"]/@data-theme' 'ayu'`
- directive `//@ has - '//script[@id="default-settings"]/@data-use_system_theme' 'false'`
