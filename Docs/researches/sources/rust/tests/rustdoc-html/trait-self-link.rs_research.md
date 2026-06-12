# Research: sources/rust/tests/rustdoc-html/trait-self-link.rs

## Purpose
Rustdoc HTML regression test for `trait-self-link`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Bar`, trait `Foo`. Implementation blocks exercise `impl Foo for Bar`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=1. Primary checked output targets include `trait_self_link/trait.Foo.html`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 6 lines with 1 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
