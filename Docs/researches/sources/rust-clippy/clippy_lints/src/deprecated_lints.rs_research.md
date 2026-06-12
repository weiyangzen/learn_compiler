# Research: sources/rust-clippy/clippy_lints/src/deprecated_lints.rs

## Purpose
This file stores Clippy's deprecated and renamed lint-name mappings, including the version each mapping was introduced.

## Important APIs and Data Structures
- `declare_with_version!` generates paired static arrays for mappings and versions.
- `DEPRECATED` maps deprecated lint names to explanatory reasons.
- `DEPRECATED_VERSION` stores the corresponding version strings.
- `RENAMED` maps old lint names to their new lint names.
- `RENAMED_VERSION` stores version metadata for renamed entries.

## Control Flow
There is no runtime control flow beyond static data initialization. The macro expands literal mapping entries into arrays used elsewhere by lint registration and diagnostics.

## Dependencies
The file is self-contained apart from the macro it defines locally and Rust static initialization. It is managed by developer tooling: comments state that `cargo dev rename_lint` and `cargo dev deprecate_lint` should be preferred.

## Integration Points
This file complements `declared_lints.rs` by keeping old lint names meaningful after renames or deprecations. Lint lookup, warning messages for renamed lints, documentation, and migration tooling depend on these arrays.

## Risks
Because this is data-heavy and generated or tool-managed, manual edits can introduce ordering mismatches between mapping arrays and version arrays. Incorrect mappings can silently direct users to the wrong lint or fail to explain a deprecation.

## Test and Build Signals
Build signals include duplicate or malformed static entries. Tests should cover renamed lint lookup, deprecated lint warnings, version reporting, and entries whose new names point to rustc built-in lints instead of Clippy names.
