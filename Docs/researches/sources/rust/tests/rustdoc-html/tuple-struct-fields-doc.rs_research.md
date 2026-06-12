# Research: sources/rust/tests/rustdoc-html/tuple-struct-fields-doc.rs

## Purpose
Rustdoc HTML regression test for `tuple-struct-fields-doc`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Foo`, enum `Bar`. The crate is named `foo` for deterministic output paths. Documentation comments or notes provide rendered prose/link input such as: `hello`; `not hello`; `Hello docs`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!has`=1, `!matches`=1, `has`=14, `matches`=2. Primary checked output targets include `foo/struct.Foo.html`, `-`, `foo/enum.Bar.html`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 50 lines with 18 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
