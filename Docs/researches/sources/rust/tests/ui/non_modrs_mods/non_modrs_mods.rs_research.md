# Research: sources/rust/tests/ui/non_modrs_mods/non_modrs_mods.rs

## Purpose
non-mod.rs module resolution compiletest coverage focused on `non_modrs_mods`. It checks that module paths are resolved through explicit filenames and directory layouts rather than only `mod.rs` conventions.

## Important APIs/Data Structures
1 `fn` item(s): `main`; 3 `mod` item(s): `modrs_mod`, `foors_mod`, `attr_mod`. No crate-level feature gates or lint controls are the main surface.

## Control Flow
The test exercises method or function calls, moves/assignments, trait object/projection forms, module declarations.

## Dependencies
Explicit dependencies include module `modrs_mod`, module `foors_mod`, module `attr_mod`, path module `some_crazy_attr_mod_dir/arbitrary_name.rs`.

## Integration Points
Integrated with module-resolution tests that compile a crate across sibling source files and path attributes. The executable path is expected to run successfully.

## Risks
Renaming files or changing module declarations can break path-resolution coverage without changing function bodies.

## Test/Build Signals
Compiletest directives: `@ run-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
