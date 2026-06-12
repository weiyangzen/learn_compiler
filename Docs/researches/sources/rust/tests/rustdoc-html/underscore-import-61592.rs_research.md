# Research: sources/rust/tests/rustdoc-html/underscore-import-61592.rs

## Purpose
Rustdoc HTML regression test for `underscore-import-61592`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
The crate is named `bar` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `!has`=2, `aux-build:issue-61592.rs`=1, `has`=6. Primary checked output targets include `bar/index.html`, `-`.

## Dependencies
source-level imports/reexports: extern crate foo; pub use foo::FooTrait as _; pub use foo::FooStruct as _; compiletest auxiliary crates declared by `//@ aux-build`; external crate linkage through `extern crate`.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 17 lines with 9 rustdoc directives. Expected output paths are rooted at crate `bar` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
