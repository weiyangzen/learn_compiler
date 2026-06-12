# Research: sources/llvm-project/mlir/test/lib/Transforms/lit.local.cfg

## Purpose
Adjusts lit discovery for transform test support sources.

## Important APIs/Data Structures
Removes `.td` from `config.suffixes`.

## Control Flow
When lit enters this library source directory, TableGen files are excluded from direct test discovery.

## Dependencies
Depends on inherited lit suffix list from the root configuration.

## Integration Points
Keeps support TableGen files such as `TestTransformsOps.td` from running as standalone mlir-tblgen tests.

## Risks
If `.td` is absent in root suffixes, removal could fail.

## Test/Build Signals
Lit should skip `.td` files in this support directory.

Source length: 2 lines.
