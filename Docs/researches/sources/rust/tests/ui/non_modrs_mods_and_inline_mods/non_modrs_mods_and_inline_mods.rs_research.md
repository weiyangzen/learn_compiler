# Research: sources/rust/tests/ui/non_modrs_mods_and_inline_mods/non_modrs_mods_and_inline_mods.rs

## Purpose
non-mod.rs module resolution compiletest coverage focused on `non_modrs_mods_and_inline_mods`. It checks that module paths are resolved through explicit filenames and directory layouts rather than only `mod.rs` conventions.

## Important APIs/Data Structures
1 `fn` item(s): `main`; 1 `mod` item(s): `x`. No crate-level feature gates or lint controls are the main surface.

## Control Flow
The test exercises method or function calls, module declarations.

## Dependencies
Explicit dependencies include module `x`.

## Integration Points
Integrated with module-resolution tests that compile a crate across sibling source files and path attributes. The compile-only success path is intentional.

## Risks
Renaming files or changing module declarations can break path-resolution coverage without changing function bodies.

## Test/Build Signals
Compiletest directives: `@ build-pass (FIXME(62277): could be check-pass?)`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
