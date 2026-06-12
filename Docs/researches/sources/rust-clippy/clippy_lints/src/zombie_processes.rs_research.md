# Research: sources/rust-clippy/clippy_lints/src/zombie_processes.rs

## Purpose

`zombie_processes.rs` implements the `ZOMBIE_PROCESSES` suspicious lint. It detects spawned `std::process::Child` values that are dropped or not definitely waited on in all code paths.

## Important APIs and Data Structures

- `ZombieProcesses` is a `LateLintPass`.
- `WaitFinder` walks an enclosing block after child creation to determine whether uses definitely call or may call `wait`.
- `VisitorState` tracks traversal before and after the spawn expression.
- `MissingWaitBranch` and `Cause` encode targeted diagnostics for early returns and incomplete branches.
- `ExitPointFinder` suppresses diagnostics when an unconditional `process::exit` or `process::abort` follows the spawn.

## Control Flow

`check_expr()` finds calls or method calls whose resulting type is diagnostic item `Child`. For let-bound children, it walks the enclosing block with `WaitFinder`, treating benign uses such as field access, shared references, `id`, and `kill` as not waiting and treating other uses conservatively as possible waits. It diagnoses no wait, early return before wait, missing else, or missing wait in one branch. Wildcard bindings and immediate semicolon drops are diagnosed directly with a `.wait()` suggestion. Before emitting, `check()` runs `ExitPointFinder` to skip cases that unconditionally terminate the process after spawning.

## Dependencies

The lint depends on Clippy helpers for function IDs and enclosing blocks, diagnostic names for `Child`, `child_id`, `child_kill`, `process_exit`, and `process_abort`, HIR visitor APIs, parent nodes, control-flow traversal, and diagnostic suggestion APIs.

## Integration Points

It is a late expression lint using type information to identify spawned child processes independent of exact constructor path. Diagnostics include notes linking branch and early-return spans and reference the standard library warning about `Child::wait`.

## Risks

The analysis is conservative and inverse: unknown uses are treated as possible waits to reduce false positives, so false negatives are expected. Control-flow modeling only handles selected `if` and return cases; loops, matches, and complex paths may be imprecise. Unconditional exit detection ignores exits nested inside control flow.

## Test and Build Signals

Tests should cover direct dropped spawns, wildcard lets, let-bound child with wait, id/kill/field-only uses, if/else paths, missing else, early returns, unconditional exit/abort, shared references, unknown function calls, loops or matches, and macro spans. Build signals include diagnostic item names and HIR visitor API stability.
