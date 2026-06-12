# Research: sources/rust/tests/rustdoc-html/wrapping.rs

## Purpose
Rustdoc HTML regression test for `wrapping`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include fn `foo`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `count`=1, `has`=1. Primary checked output targets include `wrapping/fn.foo.html`, `-`.

## Dependencies
source-level imports/reexports: use std::fmt::Debug.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 5 lines with 2 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
