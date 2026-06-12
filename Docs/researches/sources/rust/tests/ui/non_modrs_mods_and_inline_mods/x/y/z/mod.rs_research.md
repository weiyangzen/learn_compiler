# Research: sources/rust/tests/ui/non_modrs_mods_and_inline_mods/x/y/z/mod.rs

## Purpose
non-mod.rs module resolution compiletest coverage focused on `mod`. It checks that module paths are resolved through explicit filenames and directory layouts rather than only `mod.rs` conventions.

## Important APIs/Data Structures
No named top-level Rust items are central beyond local expressions or anonymous test constructs. No crate-level feature gates or lint controls are the main surface.

## Control Flow
The test exercises method or function calls.

## Dependencies
Self-contained Rust source with no explicit imports beyond the compiletest harness.

## Integration Points
Integrated with module-resolution tests that compile a crate across sibling source files and path attributes.

## Risks
Renaming files or changing module declarations can break path-resolution coverage without changing function bodies.

## Test/Build Signals
Compiletest directives: `@ ignore-auxiliary (used by `../../../non_modrs_mods_and_inline_mods.rs`)`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
