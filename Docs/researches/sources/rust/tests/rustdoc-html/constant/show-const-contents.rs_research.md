# Research: sources/rust/tests/rustdoc-html/constant/show-const-contents.rs

## Purpose
- Rustdoc HTML regression fixture focused on `show-const-contents`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/show-const-contents.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 68 source lines.

## Important APIs/Data Structures
- `const CONST_S`
- `const CONST_I32`
- `const CONST_I32_HEX`
- `const CONST_NEG_I32`
- `const CONST_EQ_TO_VALUE_I32`
- `const CONST_CALC_I32`
- `const CONST_REF_I32`
- `const CONST_I32_MAX`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[allow(deprecated, deprecated_in_future)]`
- test directive `//@ hasraw show_const_contents/constant.CONST_S.html 'show this'`
- test directive `//@ !hasraw show_const_contents/constant.CONST_S.html '; //'`
- test directive `//@ hasraw show_const_contents/constant.CONST_I32.html '= 42;'`
- test directive `//@ !hasraw show_const_contents/constant.CONST_I32.html '; //'`
- test directive `//@ hasraw show_const_contents/constant.CONST_I32_HEX.html '= 0x42;'`
- test directive `//@ !hasraw show_const_contents/constant.CONST_I32_HEX.html '; //'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 25 compiletest/rustdoc directives
- directive `//@ hasraw show_const_contents/constant.CONST_S.html 'show this'`
- directive `//@ !hasraw show_const_contents/constant.CONST_S.html '; //'`
- directive `//@ hasraw show_const_contents/constant.CONST_I32.html '= 42;'`
- directive `//@ !hasraw show_const_contents/constant.CONST_I32.html '; //'`
- directive `//@ hasraw show_const_contents/constant.CONST_I32_HEX.html '= 0x42;'`
- directive `//@ !hasraw show_const_contents/constant.CONST_I32_HEX.html '; //'`
- directive `//@ hasraw show_const_contents/constant.CONST_NEG_I32.html '= -42;'`
