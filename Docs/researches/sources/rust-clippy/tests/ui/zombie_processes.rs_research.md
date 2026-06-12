# Research: sources/rust-clippy/tests/ui/zombie_processes.rs

## Purpose
Tests detection of spawned child processes that may be dropped without `wait`, `try_wait`, or `wait_with_output`.

## Important APIs/Data Structures
Primary lint: `clippy::zombie_processes`. Uses `std::process::Command`, `Child`, `ExitStatus`, `kill`, `id`, `wait`, `try_wait`, `wait_with_output`, `process::exit`, `abort`, thread spawning, closures, and `std::io::pipe`.

## Control Flow
`main` contains many spawn scenarios. Marked cases lack unconditional waiting; controls cover expected attributes, direct waits, moved children, unconditional process termination, struct fields waited on, all branch waits, and moved thread waits.

## Dependencies
Depends on process APIs, control-flow analysis, closure capture, and branch coverage.

## Integration Points
Validates lint behavior around early returns, conditionals, helper functions, references, moved ownership, and recent regressions.

## Risks
False positives can annoy valid process management; false negatives can leave real zombie process risks.

## Test/Build Signals
UI comments identify expected `zombie_processes` diagnostics.
