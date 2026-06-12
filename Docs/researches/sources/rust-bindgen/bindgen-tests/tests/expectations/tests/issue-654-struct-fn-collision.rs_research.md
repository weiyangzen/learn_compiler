# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-654-struct-fn-collision.rs

## Purpose
checks naming collision handling between a struct and function-like source item.

## Important APIs/Data Structures
struct `foo`.

## Control Flow
no runtime control flow in the retained expectation.

## Dependencies
standalone `repr(C)` declaration.

## Integration Points
integrates bindgen name conflict resolution in the expectations suite.

## Risks
risk is duplicate Rust item names if a function and struct collide.

## Test/Build Signals
successful compilation without duplicate item errors is the signal.
