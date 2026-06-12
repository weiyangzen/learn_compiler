# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/ra_fixture.rs

## Purpose
This file supports rust-analyzer fixtures embedded in raw string literals marked with `#[rust_analyzer::rust_fixture]`. It builds a temporary `RootDatabase` for the embedded fixture and maps positions/ranges between the real source string literal and virtual fixture files.

## Important APIs/data structures
`RootDatabase::from_ra_fixture` parses fixture text into a change and applies it. `RaFixtureConfig` controls minicore and disabling. `RaFixtureAnalysis` stores the temporary database, virtual files, line offsets, sysroot file IDs, a `RangeMapper`, and the source string literal. `UpmapFromRaFixture` converts results from virtual files back to the real file. The `impl_empty_upmap_from_ra_fixture!` macro marks scalar metadata types as pass-through.

## Control flow
`analyze_ra_fixture` verifies raw-string and active-parameter attributes, extracts the literal value, strips initial newline/indentation, unescapes `@@` into `//`, records cursor marker locations, and constructs combined fixture text through `RangeMapper`. It then parses that fixture into a database and records virtual file-to-line mappings. Mapping methods translate offsets/ranges down from real source into virtual files or up from virtual results into the literal and then the real file. Collection upmapping filters failed items while preserving non-empty successful collections.

## Dependencies
The module depends on HIR semantics and active-parameter analysis, syntax string literal mapping, `test_fixture`, `RangeMapper`, `MiniCore`, file/range wrappers, smallvec, and several IDE result metadata types.

## Integration points
IDE services that operate on fixture literals can analyze embedded fixtures and then map diagnostics, references, ranges, active parameters, documentation, and symbols back to the source file containing the literal.

## Risks
Mapping is sensitive to indentation trimming, cursor removal, and multi-file line offsets. Empty collections are treated as successful but collections emptied by mapping failures become errors. FileId itself is intentionally not upmapped to avoid accidental wrong-file results.

## Test/build signals
There are no local tests in this file. The expected signals come from IDE tests that use `#[rust_analyzer::rust_fixture]` raw strings and validate mapped ranges/results.
