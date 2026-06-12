# Research: sources/rust/tests/rustdoc-html/whitespace-after-where-clause.rs

## Purpose
Rustdoc HTML regression test for `whitespace-after-where-clause`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Struct`, struct `Struct2`, enum `Cow`, enum `Cow2`, trait `ToOwned`, trait `ToOwned2`, union `Union`, union `Union2`, type `Owned`, fn `to_owned`, fn `whatever`. The crate is named `foo` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=8, `snapshot`=8. Primary checked output targets include `foo/trait.ToOwned.html`, `foo/trait.ToOwned2.html`, `foo/enum.Cow.html`, `foo/enum.Cow2.html`, `foo/struct.Struct.html`, `foo/struct.Struct2.html`, `foo/union.Union.html`, `foo/union.Union2.html`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 78 lines with 16 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
