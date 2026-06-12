# Research: sources/rust/tests/rustdoc-html/traits-in-bodies.rs

## Purpose
Rustdoc HTML regression test for `traits-in-bodies`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Bounded`, struct `SomeStruct`, struct `Point`, struct `Inception`, trait `HiddenTrait`, fn `asdf`, fn `clone`, fn `hidden_fn`, const `_FOO`, static `_BAR`. Implementation blocks exercise `impl Clone for SomeStruct`, `impl Copy for Point`, `impl Clone for Inception`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `has`=6. Primary checked output targets include `traits_in_bodies/struct.SomeStruct.html`, `-`, `traits_in_bodies/struct.Point.html`, `traits_in_bodies/struct.Inception.html`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 52 lines with 6 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
