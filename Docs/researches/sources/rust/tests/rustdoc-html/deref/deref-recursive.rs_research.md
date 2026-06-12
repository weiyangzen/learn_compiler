# Research: sources/rust/tests/rustdoc-html/deref/deref-recursive.rs

## Purpose
- Rustdoc HTML regression fixture focused on `deref-recursive`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref/deref-recursive.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 41 source lines.

## Important APIs/Data Structures
- `struct Foo`
- `struct Bar`
- `struct Baz`
- `type Target`
- `fn deref`
- `fn bar`
- `fn baz`
- `impl Deref for Foo`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::ops::Deref;`
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/struct.Foo.html'`
- test directive `//@ has '-' '//*[@id="deref-methods-Bar"]' 'Methods from Deref<Target = Bar>'`
- test directive `//@ has '-' '//*[@class="impl-items"]//*[@id="method.bar"]' 'pub fn bar(&self)'`
- test directive `//@ has '-' '//*[@id="deref-methods-Baz"]' 'Methods from Deref<Target = Baz>'`
- test directive `//@ has '-' '//*[@class="impl-items"]//*[@id="method.baz"]' 'pub fn baz(&self)'`
- test directive `//@ has '-' '//div[@class="sidebar-elems"]//h3/a[@href="#deref-methods-Bar"]' 'Methods from Deref<Target=Bar>'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 9 compiletest/rustdoc directives
- directive `//@ has 'foo/struct.Foo.html'`
- directive `//@ has '-' '//*[@id="deref-methods-Bar"]' 'Methods from Deref<Target = Bar>'`
- directive `//@ has '-' '//*[@class="impl-items"]//*[@id="method.bar"]' 'pub fn bar(&self)'`
- directive `//@ has '-' '//*[@id="deref-methods-Baz"]' 'Methods from Deref<Target = Baz>'`
- directive `//@ has '-' '//*[@class="impl-items"]//*[@id="method.baz"]' 'pub fn baz(&self)'`
- directive `//@ has '-' '//div[@class="sidebar-elems"]//h3/a[@href="#deref-methods-Bar"]' 'Methods from Deref<Target=Bar>'`
- directive `//@ has '-' '//*[@class="sidebar-elems"]//section//a[@href="#method.bar"]' 'bar'`
