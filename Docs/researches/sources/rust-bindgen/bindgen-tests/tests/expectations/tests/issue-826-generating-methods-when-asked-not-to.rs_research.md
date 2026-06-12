# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-826-generating-methods-when-asked-not-to.rs

## Purpose
guards configuration that suppresses method generation.

## Important APIs/Data Structures
struct `Foo` with generated layout but no method wrappers.

## Control Flow
no runtime control flow.

## Dependencies
standalone `repr(C)` declaration.

## Integration Points
integrates bindgen codegen options for disabling C++ method emission.

## Risks
risk is unwanted extern functions or inherent methods appearing despite configuration.

## Test/Build Signals
successful compilation and absence of method items in the snapshot are the signals.
