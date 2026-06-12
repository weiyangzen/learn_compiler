# Research: sources/rust/tests/rustdoc-html/toggle-trait-fn.rs

## Purpose
Rustdoc HTML regression test for `toggle-trait-fn`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include trait `Foo`, type `Item`, type `Item2`, fn `not_documented`, fn `is_documented`, fn `not_documented_optional`, fn `is_documented_optional`. The crate is named `foo` for deterministic output paths. Documentation comments or notes provide rendered prose/link input such as: `is documented`; `is_documented is documented`; `is_documented_optional is documented`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!has`=3, `has`=6. Primary checked output targets include `foo/trait.Foo.html`, `-`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 30 lines with 9 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
