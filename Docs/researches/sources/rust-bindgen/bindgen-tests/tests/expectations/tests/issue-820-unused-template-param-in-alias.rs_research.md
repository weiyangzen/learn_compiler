# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-820-unused-template-param-in-alias.rs

## Purpose
checks aliases whose source template parameters are unused.

## Important APIs/Data Structures
alias `Foo_self_type = u8`.

## Control Flow
no runtime flow.

## Dependencies
standalone type alias.

## Integration Points
integrates C++ template alias simplification with Rust type alias emission.

## Risks
risk is generating unused generic parameters or unresolved template names.

## Test/Build Signals
successful compilation of the simplified alias is the signal.
