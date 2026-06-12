# Research: sources/rust-clippy/clippy_lints/src/ifs/mod.rs

## Purpose

`ifs/mod.rs` declares and orchestrates Clippy's copy/paste lints for if/else chains: shared code, identical blocks, repeated conditions, and repeated function calls in conditions.

## Important APIs/Data Structures

The pass is `CopyAndPaste<'tcx>`, which stores an `InteriorMut` helper configured from `ignore_interior_mutability`. It declares `BRANCHES_SHARING_CODE`, `IF_SAME_THEN_ELSE`, `IFS_SAME_COND`, and `SAME_FUNCTIONS_IN_IF_CONDITION`, and imports helper modules for each.

## Control Flow

`check_expr` skips expanded expressions, non-if expressions, and nested else clauses. For a top-level if chain, it calls `if_sequence` to collect conditions and blocks, runs repeated-condition and repeated-function checks, runs identical-block checks unless that lint is allowed at the expression, and finally runs branch-sharing analysis when not all blocks are identical and there is a final else block.

## Dependencies

Dependencies include Clippy config, `InteriorMut`, if-chain utilities, lint-allow checks, else-clause detection, rustc HIR expressions, late lint pass traits, and local `ifs` helper modules.

## Integration Points

This file is the integration hub for the `ifs` lint family. It controls ordering so more specific diagnostics can suppress noisier branch-sharing suggestions.

## Risks

Dispatcher risk involves lint ordering and suppression: repeated block reports, branch-sharing suggestions, and user `allow` attributes must interact predictably. The pass also relies on `if_sequence` returning condition/block slices in the expected shape.

## Test/Build Signals

Tests should cover top-level vs nested else-if handling, lint allow suppression, chains with and without final else, interior mutability config, ordering among duplicate condition/body/shared-code lints, and macro expansion skips.
