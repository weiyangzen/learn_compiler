# Research: sources/rust/tests/rustdoc-html/trait-src-link.rs

## Purpose
Rustdoc HTML regression test for `trait-src-link`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Bar`, struct `Baz`, trait `Foo`, fn `required`, fn `provided`. Implementation blocks exercise `impl Foo for Bar`, `impl Foo for Baz`. The crate is named `quix` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=6. Primary checked output targets include `quix/trait.Foo.html`, `quix/struct.Bar.html`, `quix/struct.Baz.html`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 26 lines with 6 rustdoc directives. Expected output paths are rooted at crate `quix` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
