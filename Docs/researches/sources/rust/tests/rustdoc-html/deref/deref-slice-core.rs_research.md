# Research: sources/rust/tests/rustdoc-html/deref/deref-slice-core.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deref-slice-core`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref/deref-slice-core.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 22 source lines.

## Important APIs/Data Structures
- `struct MyArray`
- `type Target`
- `fn deref`
- `impl Deref for MyArray<T>`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use core::ops::Deref;`
- attribute `#[no_std]`
- test directive `//@ has 'deref_slice_core/struct.MyArray.html'`
- test directive `//@ has '-' '//*[@id="deref-methods-%5BT%5D"]' 'Methods from Deref<Target = [T]>'`
- test directive `//@ has '-' '//*[@class="impl-items"]//*[@id="method.len"]' 'pub fn len(&self)'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- `no_std` coverage can miss assumptions made by rustdoc or compiler code paths that normally see `std`.

## Test/Build Signals
- contains 3 compiletest/rustdoc directives
- directive `//@ has 'deref_slice_core/struct.MyArray.html'`
- directive `//@ has '-' '//*[@id="deref-methods-%5BT%5D"]' 'Methods from Deref<Target = [T]>'`
- directive `//@ has '-' '//*[@class="impl-items"]//*[@id="method.len"]' 'pub fn len(&self)'`
