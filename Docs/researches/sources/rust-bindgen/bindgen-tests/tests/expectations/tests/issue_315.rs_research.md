# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue_315.rs

## Purpose
checks a minimal generic type alias using historical underscore issue naming.

## Important APIs/Data Structures
alias `c<a> = a`.

## Control Flow
compile-time alias only.

## Dependencies
standalone generic alias.

## Integration Points
integrates simple C++ template typedef lowering into Rust.

## Risks
risk is rejecting lowercase generic parameter names or losing generic arity.

## Test/Build Signals
successful compilation of the alias is the signal.
