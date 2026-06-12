# Research: sources/rust/tests/rustdoc-html/unindent.rs

## Purpose
Rustdoc HTML regression test for `unindent`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Example`, struct `F`, struct `G`, struct `H`, struct `I`, struct `J`, struct `K`. The crate is named `foo` for deterministic output paths. Documentation comments or notes provide rendered prose/link input such as: ````rust`; `let example = Example::new()`; `.first()`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=8, `matches`=6. Primary checked output targets include `foo/struct.Example.html`, `-`, `foo/struct.F.html`, `foo/struct.G.html`, `foo/struct.H.html`, `foo/struct.I.html`, `foo/struct.J.html`, `foo/struct.K.html`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 62 lines with 14 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
