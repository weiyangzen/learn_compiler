# Research: sources/rust/tests/rustdoc-js/empty-type.rs

## Purpose
Rust source fixture for rustdoc search behavior in `empty-type.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include fn `baz`.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `aux-build:emptytype.rs`=1, `aux-crate:emptytype=emptytype.rs`=1, `build-aux-docs`=1, `compile-flags:`=1.

## Dependencies
source-level imports/reexports: extern crate emptytype; compiletest auxiliary crates declared by `//@ aux-build`; external crate linkage through `extern crate`.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 8 lines with 4 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
