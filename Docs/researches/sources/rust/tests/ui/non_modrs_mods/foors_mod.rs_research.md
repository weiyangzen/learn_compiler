# Research: sources/rust/tests/ui/non_modrs_mods/foors_mod.rs

## Purpose
non-mod.rs module resolution compiletest coverage focused on `foors_mod`. It checks that module paths are resolved through explicit filenames and directory layouts rather than only `mod.rs` conventions.

## Important APIs/Data Structures
4 `mod` item(s): `inner_modrs_mod`, `inner_foors_mod`, `inline`, `innie`. No crate-level feature gates or lint controls are the main surface.

## Control Flow
The test exercises method or function calls, moves/assignments, module declarations.

## Dependencies
Explicit dependencies include module `inner_modrs_mod`, module `inner_foors_mod`, module `innie`, path module `somename.rs`.

## Integration Points
Integrated with module-resolution tests that compile a crate across sibling source files and path attributes.

## Risks
Renaming files or changing module declarations can break path-resolution coverage without changing function bodies.

## Test/Build Signals
Compiletest directives: `@ ignore-auxiliary (used by `./non_modrs_mods.rs`)`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
