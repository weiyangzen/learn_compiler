# Research: sources/llvm-project/mlir/test/Integration/Dialect/EmitC/lit.local.cfg

## Purpose
This lit config excludes an EmitC helper file used for RUN-line TableGen sequences from test discovery.

## Important APIs/Data Structures
It assigns `config.excludes = ["td.mlir"]`.

## Control Flow
Lit applies the exclusion when scanning the EmitC integration directory.

## Dependencies
It depends only on lit's `config` object and the presence of `td.mlir` as an auxiliary file.

## Integration Points
The file prevents lit from trying to execute helper MLIR input as a standalone test.

## Risks
The assignment replaces inherited excludes if any exist. Renaming the helper file requires updating this config.

## Test/Build Signals
`td.mlir` should not be collected as a test.
