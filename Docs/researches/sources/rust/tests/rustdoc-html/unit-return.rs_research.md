# Research: sources/rust/tests/rustdoc-html/unit-return.rs

## Purpose
Rustdoc HTML regression test for `unit-return`, using inline compiletest directives to verify rendered pages, declarations, links, headings, source links, and CSS-visible details.

## Important APIs/Data Structures
Public/test declarations include fn `f0`, fn `f1`. The crate is named `foo` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `aux-build:unit-return.rs`=1, `has`=4. Primary checked output targets include `foo/fn.f0.html`, `foo/fn.f1.html`, `foo/fn.f2.html`, `foo/fn.f3.html`.

## Dependencies
source-level imports/reexports: extern crate unit_return; pub use unit_return::f2; pub use unit_return::f3; compiletest auxiliary crates declared by `//@ aux-build`; external crate linkage through `extern crate`.

## Integration Points
Feeds the rustdoc HTML UI/regression suite; failures indicate changes in HTML structure, item rendering, source rendering, or link generation.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 17 lines with 5 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
