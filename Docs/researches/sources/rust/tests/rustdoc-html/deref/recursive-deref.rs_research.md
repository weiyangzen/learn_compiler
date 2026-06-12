# Research: sources/rust/tests/rustdoc-html/deref/recursive-deref.rs

## Purpose
- Rustdoc HTML regression fixture focused on `recursive-deref`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref/recursive-deref.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 120 source lines.

## Important APIs/Data Structures
- `struct A`
- `struct B`
- `struct C`
- `fn c`
- `type Target`
- `fn deref`
- `struct D`
- `struct E`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::ops::Deref;`
- test directive `//@ has recursive_deref/struct.A.html '//h3[@class="code-header"]' 'impl Deref for A'`
- test directive `//@ has '-' '//*[@class="impl-items"]//*[@id="method.c"]' 'pub fn c(&self)'`
- test directive `//@ has recursive_deref/struct.B.html '//h3[@class="code-header"]' 'impl Deref for B'`
- test directive `//@ has recursive_deref/struct.C.html '//h3[@class="code-header"]' 'impl Deref for C'`
- test directive `//@ has recursive_deref/struct.D.html '//h3[@class="code-header"]' 'impl Deref for D'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 15 compiletest/rustdoc directives
- directive `//@ has recursive_deref/struct.A.html '//h3[@class="code-header"]' 'impl Deref for A'`
- directive `//@ has '-' '//*[@class="impl-items"]//*[@id="method.c"]' 'pub fn c(&self)'`
- directive `//@ has recursive_deref/struct.B.html '//h3[@class="code-header"]' 'impl Deref for B'`
- directive `//@ has recursive_deref/struct.C.html '//h3[@class="code-header"]' 'impl Deref for C'`
- directive `//@ has recursive_deref/struct.D.html '//h3[@class="code-header"]' 'impl Deref for D'`
- directive `//@ !has '-' '//*[@id="deref-methods-G"]' ''`
