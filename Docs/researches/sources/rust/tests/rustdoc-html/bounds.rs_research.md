# Research: sources/rust/tests/rustdoc-html/bounds.rs

## Purpose
- Rustdoc HTML regression fixture focused on `bounds`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/bounds.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 32 source lines.

## Important APIs/Data Structures
- `trait Eq`
- `trait Eq2`
- `trait T`
- `fn f`
- `trait T2`
- `fn empty`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has 'foo/trait.T.html'`
- test directive `//@ has - "//*[@id='tymethod.f']/h4" "fn f<'a, 'b, 'c, T>()where Self: Eq, T: Eq + 'a, 'c: 'b + 'a,"`
- test directive `//@ has 'foo/trait.T2.html'`
- test directive `//@ has - "//*[@id='tymethod.f']/h4" "fn f<T>()where Self: Eq + Eq2, T: Eq2 + Eq,"`
- test directive `//@ has 'foo/fn.empty.html'`
- test directive `//@ has - '//pre[@class="rust item-decl"]' "empty<'a, T>()where T:, 'a:,"`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `bounds.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 6 compiletest/rustdoc directives
- directive `//@ has 'foo/trait.T.html'`
- directive `//@ has - "//*[@id='tymethod.f']/h4" "fn f<'a, 'b, 'c, T>()where Self: Eq, T: Eq + 'a, 'c: 'b + 'a,"`
- directive `//@ has 'foo/trait.T2.html'`
- directive `//@ has - "//*[@id='tymethod.f']/h4" "fn f<T>()where Self: Eq + Eq2, T: Eq2 + Eq,"`
- directive `//@ has 'foo/fn.empty.html'`
- directive `//@ has - '//pre[@class="rust item-decl"]' "empty<'a, T>()where T:, 'a:,"`
