# Research: sources/rust/tests/ui/variance/variance-btree-invariant-types.rs

## Purpose

`sources/rust/tests/ui/variance/variance-btree-invariant-types.rs` is a Rust compiler UI-test source focused on variance inference, region variance, trait matching, and type parameter subtyping. The source anchors one regression or behavior check under `sources/rust/tests/ui/variance` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `use std::collections::btree_map::`
- functions: `fn iter_cov_key`, `fn iter_cov_val`, `fn iter_contra_key`, `fn iter_contra_val`, `fn range_cov_key`, `fn range_cov_val`, `fn range_contra_key`, `fn range_contra_val`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.

## Dependencies

- `use std::collections::btree_map::{IterMut, OccupiedEntry, RangeMut, VacantEntry};`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/variance`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `variance inference, region variance, trait matching, and type parameter subtyping` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 16 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Inline `//~` annotations must continue matching the compiler diagnostics.
