# Research: sources/rust/library/alloctests/tests/cow_str.rs

## Purpose
Tests `Cow<str>` concatenation, assignment concatenation, borrowed/owned state transitions, and `clone_from` behavior.

## Important APIs/Data Structures
Uses `std::borrow::Cow`, `Cow::Borrowed`, `Cow::Owned`, string `Add`, `AddAssign`, `is_borrowed`, `is_owned`, and `clone_from`.

## Control Flow
Tests combine borrowed and owned `Cow<str>` values with other cows or string slices, assert final text, and verify whether storage remains borrowed or becomes owned. `clone_from` cases verify reuse and correct state changes.

## Dependencies
Imports only `std::borrow::Cow`; string allocation behavior comes from `alloc::string` through standard APIs.

## Integration Points
Complements general borrow conversion tests by focusing on string-specific operator implementations and allocation transitions.

## Risks
State assertions are sensitive to optimization and API guarantees about when a result may remain borrowed. Concatenation tests must distinguish semantic equality from ownership state.

## Test/Build Signals
Assertions cover result content and borrowed/owned flags. Build requires the `cow_is_borrowed` feature gate from the test root.
