# Research: sources/llvm-project/mlir/test/mlir-pdll/lit.local.cfg

## Purpose
Configures PDLL test discovery and excludes include fixtures.

## Important APIs/Data Structures
Sets `config.suffixes` to `.pdll` and `.mlir`, and excludes `include`.

## Control Flow
Overrides root suffixes for this subtree so only PDLL/MLIR tests run and helper TableGen includes stay hidden.

## Dependencies
Depends on lit configuration inheritance and directory layout.

## Integration Points
Supports PDLL parser/codegen tests that include local ODS/interface fixtures.

## Risks
Tests with other extensions in this subtree will not run unless suffixes are updated.

## Test/Build Signals
Lit should collect only `.pdll` and `.mlir` files outside `include`.

Source length: 2 lines.
