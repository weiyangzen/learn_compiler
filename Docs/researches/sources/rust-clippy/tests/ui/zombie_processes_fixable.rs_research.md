# Research: sources/rust-clippy/tests/ui/zombie_processes_fixable.rs

## Purpose
Covers fixable or direct-expression spawn cases where returned `Child` values are ignored without waiting.

## Important APIs/Data Structures
Primary lint: `clippy::zombie_processes`. Uses `Command::spawn`, helper functions returning `Child`, and direct `.wait()` as a control.

## Control Flow
Ignored spawn results in `main`, `not_main`, and `spawn_proc()` call trigger diagnostics; chaining `.wait()` on the returned child is accepted.

## Dependencies
Depends on process APIs and expression-use analysis.

## Integration Points
Complements the broader process test with simple fixable diagnostics for unused child values.

## Risks
The lint must not flag immediately waited child expressions.

## Test/Build Signals
Expected diagnostics are marked beside ignored spawn expressions.
