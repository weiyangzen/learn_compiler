# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/LinalgDoc.td

## Purpose
Aggregates Linalg TableGen files for documentation generation when op definitions are split across multiple logical files.

## Important APIs/data structures
- Includes `LinalgBase.td`, `LinalgOps.td`, `LinalgRelayoutOps.td`, and `LinalgStructuredOps.td`.
- Declares no new ops or attributes itself.

## Control flow
Documentation TableGen backends read this file to see the combined Linalg dialect surface in one input. There is no runtime control flow.

## Dependencies
Depends on the included Linalg TableGen files and their transitive includes. `IR/CMakeLists.txt` uses this file in `add_mlir_doc(LinalgDoc LinalgOps Dialects/ -gen-op-doc -dialect=linalg)`.

## Integration points
This file is solely for docs integration. It allows generated operation documentation to include base, relayout, structured, and ordinary Linalg operations together.

## Risks
If a new Linalg op family is added but not included here, generated dialect documentation will be incomplete even if the build succeeds. Conversely, including files with conflicting logical units can break documentation generation.

## Test/build signals
Successful `LinalgOpsDocGen` generation is the main signal. Documentation diffs should be reviewed when changing included TableGen files.
