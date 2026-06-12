# Research: sources/llvm-project/mlir/test/lib/Dialect/Test/lit.local.cfg

## Purpose
This lit configuration adjusts local test discovery for the Test dialect test library directory.

## Important APIs/Data Structures
It uses the lit `config.suffixes` list and removes the `.td` suffix.

## Control Flow
When lit enters this directory, it mutates the active suffix set so TableGen files in the test library are not treated as runnable tests.

## Dependencies
The file depends on LLVM lit's Python configuration environment and inherited `config`.

## Integration Points
It affects discovery under `mlir/test/lib/Dialect/Test`, where `.td` files are support sources for generated code rather than test cases.

## Risks
If the global suffix set no longer includes `.td`, removal could become a configuration error depending on lit behavior. If real `.td` lit tests were added here, this file would hide them.

## Test and Build Signals
The signal is lit discovery behavior: support TableGen files should not appear as standalone tests, while normal MLIR test files remain discoverable through inherited suffixes.
