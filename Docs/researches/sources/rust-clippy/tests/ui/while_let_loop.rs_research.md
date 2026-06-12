# Research: sources/rust-clippy/tests/ui/while_let_loop.rs

## Purpose
Checks loops that can be expressed as `while let`, including `if let`, `let-else`, and `match` patterns with `break` on the nonmatching branch.

## Important APIs/Data Structures
Primary lint: `clippy::while_let_loop`. Uses `loop`, `if let`, `let ... else`, `match`, `Option`, `Result`, `Mutex`, `RefCell`, and iterator peek patterns.

## Control Flow
`main`, `let_assign`, and `issue_362` provide linting rewrites; issue functions document non-lints where breaks carry values, guards hold locks/borrows, or branches do extra work.

## Dependencies
Depends on control-flow analysis, temporary lifetime behavior, and UI expected diagnostics.

## Integration Points
Validates rewrite eligibility with temporaries, borrow scopes, let assignments, and issue regressions.

## Risks
Incorrect rewriting can extend lock/refcell borrows or move statements across loop boundaries.

## Test/Build Signals
`//@no-rustfix` prevents automated fixes while preserving diagnostic expectations.
