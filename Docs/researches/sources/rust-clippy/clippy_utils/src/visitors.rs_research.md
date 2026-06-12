# Research: sources/rust-clippy/clippy_utils/src/visitors.rs

## Purpose
Reusable HIR visitor utilities for Clippy lints. The module centralizes expression walking, local-use analysis, unsafe/const checks, value-source enumeration, and temporary-drop inspection so individual lints do not reimplement fragile rustc HIR traversal logic.

## Important APIs/Data Structures
Key APIs include `Visitable`, `Descend`, `for_each_expr_without_closures`, `for_each_expr`, `find_all_ret_expressions`, `is_res_used`, `is_local_used`, `is_const_evaluatable`, `is_expr_unsafe`, `contains_unsafe_block`, `for_each_value_source`, `for_each_local_use_after_expr`, `for_each_unconsumed_temporary`, `any_temporaries_need_ordered_drop`, `for_each_local_assignment`, `contains_break_or_continue`, and `local_used_once`. Internal visitor structs use `ControlFlow` for early exit and rustc HIR ids/types for semantic checks.

## Control Flow
Traversal starts from a `Visitable` node, invokes a closure for each expression, and conditionally descends based on `Continue`/`Descend`. Specialized visitors deliberately skip types, patterns, qpaths, anon consts, nested items, closures, or unsafe blocks depending on the query. Analyses short-circuit on `ControlFlow::Break`, and local-use scans begin from the enclosing block found via `get_enclosing_block`.

## Dependencies
Depends heavily on `rustc_hir`, `rustc_lint::LateContext`, `rustc_middle` typeck results, `rustc_span`, and Clippy utilities such as MSRV handling, const-stability checks, result path helpers, and ordered-drop detection.

## Integration Points
Used by Clippy lint implementations that need safe, consistent HIR search behavior. It integrates with rustc visitor hooks, type checking, lint contexts, and block lookup utilities, making it a shared behavioral surface for many lints.

## Risks
Risks are mostly semantic: walking too far can cross closure/item boundaries incorrectly, while walking too little can miss lint evidence. Const and unsafe checks depend on rustc `ExprKind` coverage, so new HIR variants or changed desugarings can create false positives or false negatives. Temporary analysis explicitly notes partial-consumption gaps.

## Test/Build Signals
Build signals come from compiling `clippy_utils` against rustc internals. Behavioral signals come indirectly through Clippy UI tests and lints using these helpers; failures often appear as changed diagnostics rather than direct unit-test failures.
