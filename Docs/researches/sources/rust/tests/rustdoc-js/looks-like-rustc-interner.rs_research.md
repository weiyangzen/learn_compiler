# Research: sources/rust/tests/rustdoc-js/looks-like-rustc-interner.rs

## Purpose
Rust source fixture for rustdoc search behavior in `looks-like-rustc-interner.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
The file is intentionally small and its important surface is the minimal item or directive set used to drive rustdoc output.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output. Directive mix: `aux-crate:interner=interner.rs`=1.

## Dependencies
source-level imports/reexports: extern crate interner; pub use interner::*; external crate linkage through `extern crate`.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Assertions are sensitive to exact HTML tags, CSS classes, hrefs, and pretty-printed Rust snippets. Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 5 lines with 1 rustdoc directives. Build/test success is signaled by rustdoc completing and every directive matching the generated artifact set.
