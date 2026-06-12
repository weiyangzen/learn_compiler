# Research: sources/rust/tests/rustdoc-html/use-attr.rs

## Purpose
Rustdoc HTML regression test for `use-attr`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
The file is intentionally small and its important surface is the minimal item or directive set used to drive rustdoc output.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `edition:2018`=1, `has`=2. Primary checked output targets include `use_attr/index.html`, `-`.

## Dependencies
source-level imports/reexports: pub use proc_macro_attribute; use proc_macro_derive.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets.

## Test/Build Signals
Source is 8 lines with 3 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
