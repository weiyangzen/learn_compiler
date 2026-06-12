# Research: sources/rust/tests/ui/definition-reachable/private-types.rs

## Purpose
This check-pass test verifies that type privacy is considered before requiring stability annotations for definitions that cannot be used by downstream crates.

## Important APIs/Data Structures
It defines private `private_function`, `PrivateStruct`, `PrivateEnum`, `PrivateUnion`, and `PrivateTrait`, plus a stable public macro `m()`.

## Control Flow
The program has an empty `main()` and macro body; compilation analysis is the test.

## Dependencies
It uses `decl_macro`, `staged_api`, crate-level stable attributes, and private item definitions.

## Integration Points
The test integrates privacy analysis, stability checking, and macro reachability.

## Risks
Making private items public would require stability attributes and change the expected behavior.

## Test/Build Signals
Expected signal is check-pass without stability errors for the private types and function.
