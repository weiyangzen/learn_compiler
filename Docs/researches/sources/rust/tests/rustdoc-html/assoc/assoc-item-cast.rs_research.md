# Research: sources/rust/tests/rustdoc-html/assoc/assoc-item-cast.rs

## Purpose
- Rustdoc HTML regression fixture focused on `assoc-item-cast`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/assoc/assoc-item-cast.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 14 source lines.

## Important APIs/Data Structures
- `trait Expression`
- `type SqlType`
- `trait AsExpression`
- `type Expression`
- `fn as_expression`
- `type AsExprOf`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- attribute `#[crate_name = "foo"]`
- test directive `//@ has foo/type.AsExprOf.html`
- test directive `//@ has - '//pre[@class="rust item-decl"]' 'type AsExprOf<Item, Type> = <Item as AsExpression<Type>>::Expression;'`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `assoc`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ has foo/type.AsExprOf.html`
- directive `//@ has - '//pre[@class="rust item-decl"]' 'type AsExprOf<Item, Type> = <Item as AsExpression<Type>>::Expression;'`
