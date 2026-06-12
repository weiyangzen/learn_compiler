# Research: sources/rust-clippy/clippy_lints/src/ifs/branches_sharing_code.rs

## Purpose

`branches_sharing_code.rs` implements the `BRANCHES_SHARING_CODE` helper, detecting identical leading or trailing statements across all branches of an if/else chain so shared code can be moved outside the conditional.

## Important APIs/Data Structures

The public helper is `check`. Important internals are `BlockEq`, `scan_block_for_eq`, `eq_stmts`, `eq_binding_names`, `modifies_any_local`, `adjust_by_closest_callsite`, `check_for_warn_of_moved_symbol`, and `is_expr_parent_assignment`.

## Control Flow

`check` receives the condition list, branch blocks, and original if expression from `ifs/mod.rs`. It scans the first block against all other blocks for identical leading statements, then, unless ordered-drop locals prevent it, scans trailing statements and final expressions. It builds before-if and after-if suggestions, adds notes for shared trailing code, and warns if moved local names may conflict with later references.

## Dependencies

Dependencies include Clippy span/snippet/reindent helpers, HIR equality and hashing utilities, local-capture analysis, ordered-drop analysis, expression visitors, HIR block/statement/item nodes, source-map statement spans, and hygiene callsite walking.

## Integration Points

This module is only called when the broader copy/paste pass has an if/else chain with multiple blocks and no all-identical-body diagnostic. It supplies the most complex suggestion logic in the `ifs` family.

## Risks

Risks are substantial around semantics of moving code: condition-local mutations, local bindings, ordered drops, macro callsite boundaries, final expression values, parent assignments, and name shadowing can all affect correctness. The suggestions are therefore unspecified applicability and include cautionary notes.

## Test/Build Signals

Tests should cover shared prefixes, shared suffixes, both prefix and suffix, final expressions, `let` bindings with matching names, ordered-drop locals, macro-generated statements, conditions using locals modified in branches, parent assignments, non-unit if expressions, and name conflicts after moving.
