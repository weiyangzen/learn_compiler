# Research: sources/rust/tests/rustdoc-html/unicode.rs

## Purpose
Rustdoc HTML regression test for `unicode`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Foo`, fn `foo`. Implementation blocks exercise `impl Foo`. The crate is named `unicode` for deterministic output paths. Documentation comments or notes provide rendered prose/link input such as: `# ú`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!has`=1, `has`=1. Primary checked output targets include `unicode/struct.Foo.html`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Contains non-ASCII text, making encoding and normalization part of the regression surface.

## Test/Build Signals
Source is 10 lines with 2 rustdoc directives. Expected output paths are rooted at crate `unicode` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
