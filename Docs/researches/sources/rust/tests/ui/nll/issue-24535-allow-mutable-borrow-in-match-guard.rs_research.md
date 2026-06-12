# Research: sources/rust/tests/ui/nll/issue-24535-allow-mutable-borrow-in-match-guard.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: This test illustrates that under NLL, we can remove our overly conservative approach for disallowing mutations of match inputs. See further discussion on rust-lang/rust#24535, rust-lang/rfcs#1006, and rust-lang/rfcs#107 It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
6 `fn` item(s): `main`, `rust_issue_24535`, `compare`, `rfcs_issue_1006_1`, `rfcs_issue_1006_2`, `check`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, closures/coroutines, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, loops, closures, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Explicit dependencies include `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The executable path is expected to run successfully.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
Compiletest directives: `@ run-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
