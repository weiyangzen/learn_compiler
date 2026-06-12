# Research: sources/rust/tests/ui/linkage-attr/link-section-placement.rs
## Purpose
This UI test covers `#[linkage]`, `#[link_section]`, extern statics/functions, and backend symbol linkage attribute behavior. The file comment notes: ! Test placement of functions and statics in custom link sections FIXME(static_mut_refs): Do not allow `static_mut_refs` lint

## Important APIs/Data Structures
Top-level declarations include fn `i_live_in_more_text`, static `magic`, static `mut`, fn `i_live_in_more_text`, static `magic`, static `mut`, fn `main`. Relevant crate/item attributes include `feature(cfg_target_object_format)`, `allow(static_mut_refs)`, `allow(non_upper_case_globals)`.

Key declared items:
- `fn i_live_in_more_text`
- `static magic`
- `static mut`
- `fn i_live_in_more_text`
- `static magic`
- `static mut`
- `fn main`

## Control Flow
The file is driven by free functions and item signatures; the UI harness compiles those items even when no runtime entry point is central. The compiler validates attributes on statics/functions and carries accepted linkage or section metadata toward codegen.

## Dependencies
- `feature cfg_target_object_format`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute validation, symbol visibility, LLVM/backend linkage emission, and platform-specific section handling.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- backend-specific linkage support and symbol visibility rules can differ by platform.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
