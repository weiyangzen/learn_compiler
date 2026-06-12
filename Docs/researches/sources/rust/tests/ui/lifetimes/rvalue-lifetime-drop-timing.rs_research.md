# Research: sources/rust/tests/ui/lifetimes/rvalue-lifetime-drop-timing.rs
## Purpose
This UI test targets lifetime name resolution, elision, higher-ranked binders, region inference, borrow checking, and lifetime diagnostics. The file comment notes: ! Test that destructors for temporaries run either at end of ! statement or end of block as appropriate.

## Important APIs/Data Structures
Top-level declarations include static `mut`, struct `Box`, struct `AddFlags`, fn `add_flags`, fn `arg`, fn `pass`, fn `check_flags`, impl `AddFlags`, fn `check_flags`, fn `bits`, impl `Drop`, fn `drop`, fn `main`. Relevant crate/item attributes include `feature(box_patterns)`. Macro definitions or invocations are part of the public test surface for expansion or parsing.

Key declared items:
- `static mut`
- `struct Box`
- `struct AddFlags`
- `fn add_flags`
- `fn arg`
- `fn pass`
- `fn check_flags`
- `impl AddFlags`
- `fn check_flags`
- `fn bits`
- `impl Drop`
- `fn drop`
- ... plus 1 more.

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The flow is through signature checking and borrow/region constraints; calls, assignments, returns, and trait obligations force the lifetime relationships.

## Dependencies
- `feature box_patterns`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to lifetime name resolution, elision, HRTB handling, region solving, borrow checking, and diagnostic suggestions.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- region-inference diagnostics are sensitive to borrow-checker recovery and suggestion ranking.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
