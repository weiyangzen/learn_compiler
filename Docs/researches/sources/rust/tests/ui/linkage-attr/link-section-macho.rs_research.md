# Research: sources/rust/tests/ui/linkage-attr/link-section-macho.rs
## Purpose
This UI test covers `#[linkage]`, `#[link_section]`, extern statics/functions, and backend symbol linkage attribute behavior. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `missing_section`, fn `empty_section`, fn `whitespace_section`, fn `section_too_long`, fn `segment_and_section`, fn `segment_and_section_and_comma`, fn `missing_segment_is_fine`, fn `stub_size_decimal`, fn `stub_size_hex`, fn `stub_size_oct`, fn `rest_is_ignored`. Relevant crate/item attributes include `feature(no_core, rustc_attrs, lang_items)`, `no_core`, `crate_type = "lib"`.

Key declared items:
- `fn missing_section`
- `fn empty_section`
- `fn whitespace_section`
- `fn section_too_long`
- `fn segment_and_section`
- `fn segment_and_section_and_comma`
- `fn missing_segment_is_fine`
- `fn stub_size_decimal`
- `fn stub_size_hex`
- `fn stub_size_oct`
- `fn rest_is_ignored`

## Control Flow
The file is driven by free functions and item signatures; the UI harness compiles those items even when no runtime entry point is central. The compiler validates attributes on statics/functions and carries accepted linkage or section metadata toward codegen. The source contains 4 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `use minicore::*`
- `extern crate minicore`
- `feature no_core`
- `feature rustc_attrs`
- `feature lang_items`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute validation, symbol visibility, LLVM/backend linkage emission, and platform-specific section handling.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- auxiliary-crate compilation order and crate metadata are part of the test surface.
- backend-specific linkage support and symbol visibility rules can differ by platform.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 4 total; samples: `~^ ERROR invalid Mach-O section specifier`; `~^ ERROR invalid Mach-O section specifier`; `~^ ERROR invalid Mach-O section specifier`; `~^ ERROR invalid Mach-O section specifier`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
