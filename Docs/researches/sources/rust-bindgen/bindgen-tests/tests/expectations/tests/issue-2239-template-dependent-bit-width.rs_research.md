# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-2239-template-dependent-bit-width.rs

## Purpose
verifies template-dependent bit-width aliases resolve to usable Rust aliases and structs.

## Important APIs/Data Structures
struct `b`, aliases `b_td<a>` and `b_ta<a>`, and struct `b_foo`.

## Control Flow
no runtime flow; alias resolution is the key generated behavior.

## Dependencies
standalone except for primitive Rust types.

## Integration Points
integrates with C++ template analysis where dependent names must not produce unresolved Rust types.

## Risks
risk is unresolved generic aliases or accidental shadowing of template parameter names.

## Test/Build Signals
successful compilation of the generic aliases and `repr(C)` structs is the build signal.
