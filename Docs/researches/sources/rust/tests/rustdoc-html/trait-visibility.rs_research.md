# Research: sources/rust/tests/rustdoc-html/trait-visibility.rs

## Purpose
Rustdoc HTML regression test for `trait-visibility`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
The crate is named `foo` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `aux-build:trait-visibility.rs`=1, `has`=1. Primary checked output targets include `foo/trait.Bar.html`.

## Dependencies
source-level imports/reexports: extern crate trait_visibility; pub use trait_visibility::Bar; compiletest auxiliary crates declared by `//@ aux-build`; external crate linkage through `extern crate`.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 8 lines with 2 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
