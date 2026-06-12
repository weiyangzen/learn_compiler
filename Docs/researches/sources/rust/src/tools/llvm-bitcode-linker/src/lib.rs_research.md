# Research: sources/rust/src/tools/llvm-bitcode-linker/src/lib.rs

## Purpose
`lib.rs` defines the public library boundary for `llvm-bitcode-linker`.

## Important APIs/data structures
It declares private modules `linker`, `opt`, and `target`, then re-exports `Session`, `Optimization`, and `Target`.

## Control flow
There is no runtime control flow. The file controls module visibility and crate API shape.

## Dependencies
It depends on the local module files only.

## Integration points
The CLI binary imports the re-exported types from this library. External crates could also use these exports if the crate is built as a library, though the package is unpublished.

## Risks
Changing re-exports is a breaking API change for the binary and any internal users. Keeping modules private limits accidental coupling but requires new APIs to be explicitly exported.

## Test/build signals
Successful compilation verifies all re-exported items exist and module paths are correct.
