# Research: sources/rust/tests/ui/delegation/body-identity-glob.rs

## Purpose
This check-pass test verifies that a single explicit delegation body can be shared by every item selected through a trait glob.

## Important APIs/Data Structures
`Trait` defines `foo` and `bar`. `u8` implements `Trait`. `S(u8)` implements `Trait` by `reuse Trait::*` with a body that imports `check`, builds a small array through `Option::map`, and returns `check(&self.0)`.

## Control Flow
`main()` constructs `S(0)` and calls both delegated methods. Each method evaluates the shared body against `self`.

## Dependencies
It depends on `fn_delegation` and a local helper module `to_import`.

## Integration Points
This tests glob delegation expansion, identity body reuse, body-local `use`, closure lowering inside a delegation body, and receiver mapping.

## Risks
If one method signature changes, the shared body may no longer typecheck for all delegated items.

## Test/Build Signals
Expected signal is successful checking and calls to both `s.foo()` and `s.bar()`.
