# Research: sources/rust/tests/rustdoc-html/deref/negative-deref-impl-128801.rs

## Purpose
- Rustdoc HTML regression fixture focused on `negative-deref-impl-128801`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/deref/negative-deref-impl-128801.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 23 source lines.

## Important APIs/Data Structures
- `struct Source`
- `impl !std::ops::Deref for Source`
- `impl !std::ops::DerefMut for Source`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[feature(negative_impls)]`
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/struct.Source.html`
- test directive `//@ has - '//*[@class="impl"]//h3[@class="code-header"]' 'impl !Deref for Source'`
- test directive `//@ has - '//*[@class="impl"]//h3[@class="code-header"]' 'impl !DerefMut for Source'`
- test directive `//@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#trait-implementations"]' 'Trait Implementations'`
- test directive `//@ has - '//*[@class="sidebar-elems"]//section//a' '!Deref'`
- test directive `//@ has - '//*[@class="sidebar-elems"]//section//a' '!DerefMut'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `deref`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.

## Test/Build Signals
- contains 6 compiletest/rustdoc directives
- directive `//@ has foo/struct.Source.html`
- directive `//@ has - '//*[@class="impl"]//h3[@class="code-header"]' 'impl !Deref for Source'`
- directive `//@ has - '//*[@class="impl"]//h3[@class="code-header"]' 'impl !DerefMut for Source'`
- directive `//@ has - '//div[@class="sidebar-elems"]//h3/a[@href="#trait-implementations"]' 'Trait Implementations'`
- directive `//@ has - '//*[@class="sidebar-elems"]//section//a' '!Deref'`
- directive `//@ has - '//*[@class="sidebar-elems"]//section//a' '!DerefMut'`
