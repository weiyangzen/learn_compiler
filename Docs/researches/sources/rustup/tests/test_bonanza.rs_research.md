# Research: sources/rustup/tests/test_bonanza.rs

## Purpose
This is the top-level rustup integration-test crate entry point for the suite modules.

## Important APIs/data structures
The only crate-level setting is `#![recursion_limit = "256"]`, which supports macro-heavy test code such as snapshot assertions. It then declares `mod suite;`.

## Control flow
Compiling this file pulls in `tests/suite/mod.rs`, which expands to the full suite module graph. Runtime test control is delegated entirely to those modules.

## Dependencies
It depends on the sibling `suite` module and any dependencies used by the tests declared there.

## Integration points
This file is the harness boundary used by Cargo's integration test discovery. It aggregates rustup's suite tests into one integration test target.

## Risks
Because this file is minimal, risk is mostly indirect. A too-low recursion limit can break macro expansion; failing to import `suite` would drop the entire test group.

## Test/build signals
Successful build confirms the suite module tree compiles as one integration test crate. Runtime signals come from the tests inside `suite`.
