# Research: sources/llvm-project/mlir/test/lib/Interfaces/TilingInterface/lit.local.cfg

## Purpose
This lit configuration prevents `.td` files in the TilingInterface test support directory from being treated as lit tests.

## Important APIs/Data Structures
- It mutates `config.suffixes` by removing `.td`.

## Control Flow
When lit enters this directory, the local config removes the TableGen suffix from test discovery.

## Dependencies
The file depends on lit's `config` object and inherited suffix configuration.

## Integration Points
It allows `TestTilingInterfaceTransformOps.td` to remain a source file for TableGen generation rather than a test case.

## Risks
If `.td` is not present in inherited suffixes, removal may depend on lit behavior. The file is intentionally minimal and directory-scoped.

## Test/Build Signals
Expected signal is that lit does not attempt to run the local `.td` file as a test, while CMake still uses it for TableGen generation.
