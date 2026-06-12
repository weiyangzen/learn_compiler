# Research: sources/rust/src/tools/clippy/clippy_dev/src/deprecate_lint.rs

## Purpose

`deprecate_lint.rs` is an older lint lifecycle helper for deprecating or uplifting lints. It adds deprecated/renamed lint metadata, removes lint declarations and test assets, and regenerates lint files.

## Important APIs and Data Structures

Public functions are `deprecate` and `uplift`. Internal helpers include `remove_lint_declaration`, `remove_lint`, `remove_test_assets`, and `remove_impl_lint_pass`. It uses `DeprecatedLint`, `RenamedLint`, `Lint`, `ParseCx`, `Version`, and `generate_lint_files`.

## Control Flow

`deprecate` finds the lint declaration, inserts a sorted deprecated lint record, computes the module path, removes the declaration or whole file, removes UI assets, and regenerates lint files. `uplift` similarly inserts a renamed lint record pointing to rustc, updates rename targets, removes source/test assets, and regenerates files.

## Dependencies

The file depends on Clippy dev parser/update modules, filesystem operations, paths, and version formatting. It references a `crate::update_lints` module path that is not declared in the provided `lib.rs`, indicating this file may be stale relative to newer `edit_lints.rs`.

## Integration Points

Its intended integration is the `cargo dev deprecate` and uplift workflow, but the current command dispatcher uses `edit_lints.rs` instead. The file documents older behavior and may remain as leftover or transitional code.

## Risks

If compiled, the stale `crate::update_lints` import would fail unless another module exists outside the provided list. File deletion is broad and can remove UI assets, so any active use needs careful review.

## Test and Build Signals

Signals would include successful `clippy_dev` compilation, deprecate/uplift commands updating deprecated lint metadata, removed declarations, regenerated lint files, and UI tests requiring bless updates. Current build status should confirm whether this file is still part of the crate.
