# Research: sources/rust/src/tools/clippy/clippy_lints/src/zombie_processes.rs

## Purpose
This file implements `ZOMBIE_PROCESSES`, a suspicious lint that warns when a spawned `std::process::Child` is not unconditionally waited on.

## Important APIs/Data Structures
- `ZombieProcesses` is a late lint pass.
- `WaitFinder` walks uses of a local child binding after creation.
- `VisitorState`, `MissingWaitBranch`, `Cause`, `ExitPointFinder`, and `ExitPointState` model post-spawn control flow and diagnostics.
- `MaybeWait` and `ExitCallFound` are visitor break markers.

## Control Flow
`check_expr` finds expressions typed as `Child`. If assigned to a binding, it walks the enclosing block from creation onward: benign uses include fields, immutable references, semicolon drops, `id`, and `kill`; any other use is conservatively treated as possibly waiting. It records early returns and missing wait paths through `if` branches. Immediate drops via `let _ =` or semicolon statements lint directly. Before reporting, `check` scans for unconditional `process::exit` or `abort` after the spawn and suppresses the lint if found.

## Dependencies
It uses Clippy diagnostics, function and block helpers, path/diagnostic symbols for `Child`, `child_id`, `child_kill`, `process_exit`, and `process_abort`, rustc HIR visitors, parent nodes, nested body filters, and source spans.

## Integration Points
The lint relies on type checking to identify `Child` creation regardless of exact spawn call spelling. It integrates with HIR block traversal to reason about all reachable uses in the enclosing block.

## Risks
The analysis is intentionally conservative in favor of false negatives: unknown uses are treated as possible waits. Control-flow reasoning is limited to local block traversal and simple if/return/exit shapes, so complex loops or function calls may not be modeled precisely.

## Test/Build Signals
Tests should cover immediate drop, `let _`, local binding with wait, kill/id/field uses only, early returns, missing else, both branches waiting, unconditional exit/abort, nested control flow, and non-Child types. Build signals include HIR visitor, parent-node, or diagnostic symbol changes.
