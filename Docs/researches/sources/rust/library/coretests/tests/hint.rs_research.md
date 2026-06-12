# Research: sources/rust/library/coretests/tests/hint.rs

## Purpose
This file tests `core::hint::select_unpredictable`, especially drop behavior and panic safety. It verifies that only the selected value is returned and that unselected temporaries are dropped exactly once.

## Important APIs/Data Structures
The tests use `core::cell::Cell` to count drops and local `Drop` implementations to observe which values are destroyed. The central API is `select_unpredictable`, enabled by the crate's const-select feature gates.

## Control Flow
One test selects between two drop-counting values and checks the selected result plus final drop counts. Another test introduces a panicking drop path to ensure unwinding does not cause double-drops or leak selected/unselected values.

## Dependencies
The file depends on `core::hint`, `Cell`, `Drop`, and the test harness. Panic behavior matters for the second test.

## Integration Points
It is pulled in through the crate root `hint` module and guards low-level hint semantics used by optimizers and const/runtime code paths.

## Risks
The main risks are incorrect move semantics, double-drop during panic, leaking the unselected value, or compiler optimization assumptions changing observable destruction order.

## Test/Build Signals
Passing tests signal that `select_unpredictable` preserves ownership semantics while allowing branch-prediction hinting.
