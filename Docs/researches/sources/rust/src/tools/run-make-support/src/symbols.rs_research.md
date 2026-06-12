# Research: sources/rust/src/tools/run-make-support/src/symbols.rs

## Purpose
This module inspects object files and dynamic exports for symbol presence in run-make tests.

## Important APIs/Data Structures
Public APIs include `exported_dynamic_symbol_names`, `object_contains_any_symbol_substring`, `object_contains_any_symbol`, `object_contains_all_symbol_substring`, and `object_contains_all_symbols`. Outcome enums are `ContainsAllSymbolSubstringsOutcome` and `ContainsAllSymbolsOutcome`.

## Control Flow
Helpers read object bytes through `crate::fs::read`, parse with `object::File`, iterate exports or symbols, and compare names by exact byte match or substring windows. "All" variants build a `BTreeSet` of missing candidates and return structured outcomes.

## Dependencies
It depends on the `object` crate, `BTreeSet`, std path APIs, and `crate::fs`.

## Integration Points
Codegen/linking tests use these helpers to assert symbol retention, export behavior, and object contents without shelling out to nm/readobj.

## Risks
The object crate does not cover PDB symbol lookup for MSVC binaries, which the file documents. Symbol decoration and calling conventions are caller responsibilities. `sym.name_bytes().unwrap()` can panic for malformed symbols.

## Test/Build Signals
Successful symbol checks return booleans or `Ok` outcomes; missing symbols return structured missing sets for tests to assert or print.
