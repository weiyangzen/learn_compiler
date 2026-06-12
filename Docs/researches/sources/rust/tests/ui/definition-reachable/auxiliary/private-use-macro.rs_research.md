# Research: sources/rust/tests/ui/definition-reachable/auxiliary/private-use-macro.rs

## Purpose
This auxiliary crate tests macro reachability through a private `use` binding. The macro expands to an imported static rather than its defining path.

## Important APIs/Data Structures
Private module `n` defines public static `S: i32 = 57`. A private `use n::S;` brings it into scope. Public macro `m()` expands to `S`.

## Control Flow
The macro expansion resolves `S` through the private import and evaluates to `57`.

## Dependencies
It uses `decl_macro` and no external crates.

## Integration Points
The paired run-pass test validates that a private import used by an exported macro is definition-reachable.

## Risks
Changing the macro to use `n::S` directly would stop testing private-use reachability.

## Test/Build Signals
Expected signal is successful aux build and downstream run-pass assertion of `57`.
