# Research: sources/rust/tests/rustdoc-html/constant/const-underscore.rs

## Purpose
- Rustdoc HTML regression fixture focused on `const-underscore`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/const-underscore.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 7 source lines.

## Important APIs/Data Structures
- `const _`
- `fn implementation_detail`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[no_mangle]`
- test directive `//@ compile-flags: --document-private-items`
- test directive `//@ !has const_underscore/constant._.html`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ compile-flags: --document-private-items`
- directive `//@ !has const_underscore/constant._.html`
