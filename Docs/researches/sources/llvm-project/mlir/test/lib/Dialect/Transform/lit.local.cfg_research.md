# Research: sources/llvm-project/mlir/test/lib/Dialect/Transform/lit.local.cfg

## Purpose
This lit configuration prevents Transform dialect extension TableGen support files from being collected as runnable tests.

## Important APIs/Data Structures
It mutates the lit `config.suffixes` list by removing `.td`.

## Control Flow
On entry to this directory, lit applies the local configuration and excludes `.td` files from test discovery.

## Dependencies
The file depends on LLVM lit's Python config object and inherited suffix list.

## Integration Points
It applies to `mlir/test/lib/Dialect/Transform`, where `.td` files generate C++ test extension code rather than contain test scripts.

## Risks
If `.td` is not present in the suffix list, lit behavior determines whether removal is harmless or errors. Any future runnable TableGen tests in this folder would be hidden.

## Test and Build Signals
The relevant signal is lit discovery: only intended test suffixes should be collected, while `TestTransformDialectExtension.td` remains a support source.
