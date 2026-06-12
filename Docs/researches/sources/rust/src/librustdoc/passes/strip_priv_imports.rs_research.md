# Research: sources/rust/src/librustdoc/passes/strip_priv_imports.rs

## Purpose
This pass removes private import statements, including `use` and `extern crate`, from the clean crate when documenting private items requires import cleanup.

## Important APIs/Data Structures
`STRIP_PRIV_IMPORTS` is the pass descriptor. The pass function constructs the shared `ImportStripper` with `TyCtxt`, output-format flag, and document-hidden flag.

## Control Flow
`strip_priv_imports` gets JSON-output state from `DocContext`, instantiates `ImportStripper`, and folds the crate. All actual filtering logic is in `stripper.rs`: hidden imports are removed when hidden docs are not requested, and imports/extern crates with non-public visibility are removed.

## Dependencies
The file depends on clean `Crate`, `DocContext`, `DocFolder`, and the shared `ImportStripper` utility.

## Integration Points
It is conditionally scheduled when `--document-private-items` is passed, because private item output still should not preserve private import statements in the same way normal items are preserved.

## Risks
The behavior differs for JSON output, where imported target hiddenness is used rather than the import item's own hiddenness. Any changes to import visibility semantics are centralized in `ImportStripper`.

## Test/Build Signals
No local tests are defined. Build coverage verifies pass wiring; rustdoc output tests should cover private imports and extern crates.
