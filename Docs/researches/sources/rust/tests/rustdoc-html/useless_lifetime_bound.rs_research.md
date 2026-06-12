# Research: sources/rust/tests/rustdoc-html/useless_lifetime_bound.rs

## Purpose
Rustdoc HTML regression test for `useless_lifetime_bound`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include struct `Scope`, struct `SomeStruct`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!has`=2, `has`=2. Primary checked output targets include `useless_lifetime_bound/struct.Scope.html`, `-`.

## Dependencies
source-level imports/reexports: use std::marker::PhantomData.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 13 lines with 4 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
