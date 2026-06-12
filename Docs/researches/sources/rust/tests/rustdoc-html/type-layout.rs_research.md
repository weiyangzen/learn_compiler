# Research: sources/rust/tests/rustdoc-html/type-layout.rs

## Purpose
Rustdoc HTML regression test for `type-layout`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Foo`, struct `X`, struct `Y`, struct `Z`, struct `Generic`, struct `GenericLifetimes`, struct `Unsized`, struct `RigidAlias`, struct `Uninhabited2`, enum `Bar`, enum `Variants`, enum `WithNiche`, enum `Uninhabited`, trait `Project`, and additional declarations.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!hasraw`=4, `compile-flags:`=1, `has`=2, `hasraw`=35. Primary checked output targets include `type_layout/struct.Foo.html`, `-`, `type_layout/enum.Bar.html`, `type_layout/union.Baz.html`, `type_layout/struct.X.html`, `type_layout/struct.Y.html`, `type_layout/struct.Z.html`, `type_layout/struct.Generic.html`, and more generated pages.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 100 lines with 42 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
