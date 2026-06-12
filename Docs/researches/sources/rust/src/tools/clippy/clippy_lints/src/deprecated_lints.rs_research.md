# Research: sources/rust/src/tools/clippy/clippy_lints/src/deprecated_lints.rs

## Purpose
This file records deprecated and renamed Clippy lint names and their version metadata. It lets Clippy report useful compatibility messages for old lint names instead of treating every historical name as unknown.

## Important APIs/Data Structures
The local `declare_with_version!` macro creates paired static slices: `DEPRECATED` with `(old_lint, reason)` tuples, `DEPRECATED_VERSION` with version strings, `RENAMED` with `(old_lint, new_lint)` tuples, and `RENAMED_VERSION` with version strings.

## Control Flow
There is no pass control flow. The macro expands static tables, and consumers elsewhere query those tables when processing lint names and diagnostics.

## Dependencies
This file depends only on Rust macro expansion and static slice construction. Its correctness depends on Clippy developer tooling, specifically the comments directing maintainers to use `cargo dev rename_lint` and `cargo dev deprecate_lint`.

## Integration Points
The tables integrate with lint-name resolution, user-facing diagnostics for renamed/deprecated lint attributes, and migration compatibility for old Clippy configurations.

## Risks
The table must stay sorted/consistent with tooling expectations. Incorrect version strings or stale mappings can mislead users, and duplicate old names can create ambiguous compatibility behavior. Manual edits are especially risky because the file is tooling-managed.

## Test/Build Signals
Signals include compile-time construction of the static slices, tests for old lint names in attributes/configuration, and developer-tool checks that renamed/deprecated lint metadata remains synchronized with the active lint registry.
