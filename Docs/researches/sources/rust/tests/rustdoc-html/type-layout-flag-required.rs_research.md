# Research: sources/rust/tests/rustdoc-html/type-layout-flag-required.rs

## Purpose
Rustdoc HTML regression test for `type-layout-flag-required`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Foo`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!hasraw`=1. Primary checked output targets include `type_layout_flag_required/struct.Foo.html`.

## Dependencies
no explicit source imports; relies on Rust prelude/core language items and the rustdoc test harness.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 4 lines with 1 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
