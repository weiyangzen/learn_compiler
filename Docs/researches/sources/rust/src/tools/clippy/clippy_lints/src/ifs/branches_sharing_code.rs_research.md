# Research: sources/rust/src/tools/clippy/clippy_lints/src/ifs/branches_sharing_code.rs

## Purpose
This file implements `BRANCHES_SHARING_CODE`, detecting identical statements or final expressions shared by every branch of an `if` chain and suggesting moving them before or after the conditional.

## Important APIs/Data Structures
`check` is the entry point. `BlockEq` records how many equal statements exist at the start, where equal trailing statements begin, and locals that would move. Core helpers include `scan_block_for_eq`, `eq_stmts`, `eq_binding_names`, `modifies_any_local`, `adjust_by_closest_callsite`, `check_for_warn_of_moved_symbol`, and `is_expr_parent_assignment`.

## Control Flow
The checker requires multiple branch blocks. It scans the first block against all other blocks from the start, stopping when statements differ, bindings differ, a statement modifies locals used in conditions, or a local needs ordered drop. It then hashes and compares trailing statements/final expressions from the end. Matching spans are converted into source suggestions that move duplicated code before and/or after the if expression, with notes when expression-valued conditionals or assignments need manual adjustment.

## Dependencies
The implementation uses `SpanlessEq`, `HirEqInterExpr`, expression/statement hashing, local capture analysis, ordered-drop checks, source indentation and snippet utilities, macro callsite hygiene walking, and HIR visitors.

## Integration Points
`ifs/mod.rs` invokes this only when the if chain has a final else and `IF_SAME_THEN_ELSE` did not already consider all branches identical. The lint emits multipart diagnostics through Clippy's source suggestion APIs.

## Risks
Moving code across branch boundaries can change lifetimes, drops, local name resolution, and expression result behavior. The implementation has guards for condition-local modification, ordered drop, macro callsite boundaries, and moved-name warnings, but suggestions remain `Unspecified` applicability. The logic is complex and compiler HIR/hygiene changes can affect equality.

## Test/Build Signals
Tests should cover shared prefix, shared suffix, both prefix and suffix, final expressions, locals declared in shared code, moved-value name conflicts, macro-expanded statements, ordered-drop locals, if expressions used as values, and assignments from if expressions.
