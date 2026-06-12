# Research: sources/rust/tests/ui/non_modrs_mods/some_crazy_attr_mod_dir/inner_modrs_mod/mod.rs

## Purpose
non-mod.rs module resolution compiletest coverage focused on `mod`. It checks that module paths are resolved through explicit filenames and directory layouts rather than only `mod.rs` conventions.

## Important APIs/Data Structures
1 `mod` item(s): `innest`. No crate-level feature gates or lint controls are the main surface.

## Control Flow
The test exercises module declarations.

## Dependencies
Explicit dependencies include module `innest`.

## Integration Points
Integrated with module-resolution tests that compile a crate across sibling source files and path attributes. The executable path is expected to run successfully.

## Risks
Renaming files or changing module declarations can break path-resolution coverage without changing function bodies.

## Test/Build Signals
Compiletest directives: `@ run-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
