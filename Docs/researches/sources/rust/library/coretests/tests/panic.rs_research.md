# Research: sources/rust/library/coretests/tests/panic.rs

## Purpose
This module is the entry point for panic-related coretests in this subset.

## Important APIs/Data Structures
It contains a single module declaration, `mod location;`, which includes the `panic/location.rs` test suite.

## Control Flow
There is no local runtime control flow. Test discovery proceeds into the `location` submodule.

## Dependencies
It depends on the sibling `panic/location.rs` module and its helper files.

## Integration Points
This file connects panic location tests into the broader coretests test crate.

## Risks
The only local risk is module wiring: renaming or moving `location.rs` without updating this file would remove the panic-location coverage from the test run.

## Test/Build Signals
Compilation confirms the location submodule is reachable. Runtime signals come from the tests defined in `panic/location.rs`.
