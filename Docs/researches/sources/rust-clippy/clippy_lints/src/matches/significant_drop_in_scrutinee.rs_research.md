# Research: sources/rust-clippy/clippy_lints/src/matches/significant_drop_in_scrutinee.rs

## Purpose
Warns when a match, if-let, while-let, or for-loop desugaring keeps a temporary with significant `Drop` alive for the whole construct. This is especially important for guards such as mutex locks, where extended lifetimes can deadlock.

## Important APIs/Data Structures
Entry points are `check_match`, `check_if_let`, and `check_while_let`. Important structures include `Suggestion`, `SigDropChecker`, `SigDropHolder`, `SigDropHelper`, `FoundSigDrop`, and `ArmSigDropHelper`.

## Control Flow
The public checks normalize the relevant scrutinee and branch bodies, then call `check`. `SigDropHelper` walks the scrutinee expression, detects significant-drop temporaries and reference-peeling cases, and records replacement spans. Diagnostics label the lifetime endpoint and any significant drops created in arms; suggestions move the temporary before the match except for while-let, where the safe rewrite is more complex.

## Dependencies
Uses `clippy_utils` significant-drop attributes/symbols, type region utilities, snippets, indentation, lint allowance checks, and visitors. Rustc type, region, HIR visitor, and diagnostic APIs are central.

## Integration Points
Dispatched from `matches/mod.rs` under `SIGNIFICANT_DROP_IN_SCRUTINEE` for match-like constructs and for-loop desugars.

## Risks
This lint is lifetime-sensitive. Incorrect suggestions can alter borrow lifetimes, deref levels, or loop semantics, which is why while-let suppresses automatic suggestions.

## Test/Build Signals
Tests should include mutex guards, custom significant-drop types, copied values, reference-returning calls, match/if-let/while-let/for-loop forms, arm-created drops, unit-return temporaries, and allow attributes.
