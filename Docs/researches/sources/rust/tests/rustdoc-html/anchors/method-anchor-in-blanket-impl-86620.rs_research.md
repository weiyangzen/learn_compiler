# Research: sources/rust/tests/rustdoc-html/anchors/method-anchor-in-blanket-impl-86620.rs

## Purpose
- Rustdoc HTML regression fixture focused on `method-anchor-in-blanket-impl-86620`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/anchors/method-anchor-in-blanket-impl-86620.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 11 source lines.

## Important APIs/Data Structures
- `struct S`
- `extern crate issue_86620_1`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use issue_86620_1::*;`
- `extern crate issue_86620_1;`
- attribute `#[crate_name = "foo"]`
- test directive `//@ aux-build:issue-86620-1.rs`
- test directive `//@ !has foo/struct.S.html '//*[@id="method.vzip"]//a[@class="fnname"]/@href' #tymethod.vzip`
- test directive `//@ has foo/struct.S.html '//*[@id="method.vzip"]//a[@class="anchor"]/@href' #method.vzip`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `anchors`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ aux-build:issue-86620-1.rs`
- directive `//@ !has foo/struct.S.html '//*[@id="method.vzip"]//a[@class="fnname"]/@href' #tymethod.vzip`
- directive `//@ has foo/struct.S.html '//*[@id="method.vzip"]//a[@class="anchor"]/@href' #method.vzip`
