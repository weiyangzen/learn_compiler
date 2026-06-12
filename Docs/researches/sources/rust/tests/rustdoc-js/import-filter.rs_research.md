# Research: sources/rust/tests/rustdoc-js/import-filter.rs

## Purpose
Rust source fixture for rustdoc search behavior in `import-filter.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `Bar`. The crate is named `foo` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
source-level imports/reexports: pub use crate::Bar as st; external crate linkage through `extern crate`.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Cross-crate or auxiliary-crate setup must stay synchronized with expected reexport paths and generated URLs.

## Test/Build Signals
Source is 7 lines with 0 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
