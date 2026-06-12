# Research: sources/llvm-project/mlir/examples/standalone/test/CAPI/lit.local.cfg

## Purpose
Configures lit to treat C files in the standalone C API test directory as tests.

## Important APIs/Data Structures
Mutates `config.suffixes` by adding `.c`.

## Control Flow
When lit enters this directory, the local config extends the accepted test suffix list.

## Dependencies
Depends on lit's `config` object from the parent test configuration.

## Integration Points
Allows `standalone-capi-test.c` to be discovered as a lit test alongside `.mlir` tests.

## Risks
If the parent suite lacks C test substitutions or build dependencies, suffix discovery alone is insufficient.

## Test/Build Signals
Lit lists and runs `.c` tests in this directory.
