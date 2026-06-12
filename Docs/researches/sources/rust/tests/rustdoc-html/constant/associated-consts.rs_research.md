# Research: sources/rust/tests/rustdoc-html/constant/associated-consts.rs

## Purpose
- Rustdoc HTML regression fixture focused on `associated-consts`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/constant/associated-consts.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 51 source lines.

## Important APIs/Data Structures
- `trait Trait`
- `const FOO`
- `fn foo`
- `struct Bar`
- `enum Foo`
- `struct Baz`
- `enum Quux`
- `impl Trait for Bar`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/struct.Bar.html'`
- test directive `//@ !has - '//div[@class="sidebar-elems"]//h3' 'Associated Constants'`
- test directive `//@ !has - '//div[@class="sidebar-elems"]//a' 'FOO'`
- test directive `//@ has 'foo/enum.Foo.html'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `constant`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 12 compiletest/rustdoc directives
- directive `//@ has 'foo/struct.Bar.html'`
- directive `//@ !has - '//div[@class="sidebar-elems"]//h3' 'Associated Constants'`
- directive `//@ !has - '//div[@class="sidebar-elems"]//a' 'FOO'`
- directive `//@ has 'foo/enum.Foo.html'`
- directive `//@ has 'foo/struct.Baz.html'`
