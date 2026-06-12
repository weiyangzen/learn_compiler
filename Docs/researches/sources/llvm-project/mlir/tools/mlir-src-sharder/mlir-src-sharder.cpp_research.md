# Research: sources/llvm-project/mlir/tools/mlir-src-sharder/mlir-src-sharder.cpp

## Purpose
This tool reads an input source file and writes a version prefixed with `#define GET_OP_DEFS_<index>`, allowing generated operation definitions to be split into shards. It also supports depfile generation and write-if-changed behavior.

## Important APIs/data structures
- CLI options include `--op-shard-index`, positional input, `-o`, `-I`, `-d`, `--write-if-changed`, and ignored `-D` macro names.
- `createDependencyFile` writes a simple depfile target with no dependencies.
- `llvm::MemoryBuffer` holds input and optional existing output.
- `llvm::ToolOutputFile` handles output and depfile commits.

## Control flow
`main` resets command-line parsing to avoid TableGen option collisions, declares options, re-registers ignored `-D`, parses arguments, opens input, builds output text containing the shard macro plus original contents, optionally skips writing if output is unchanged, writes the output file, and always writes the depfile when requested.

## Dependencies
It depends on MLIR file utilities, LLVM command-line/init/memory-buffer/tool-output support, and TableGen-linked command-line behavior.

## Integration points
The tool supports MLIR generated-source sharding workflows, especially generated op definition files that use `GET_OP_DEFS_<N>` macros.

## Risks
The include directory option is accepted but unused in local logic, likely for command-line compatibility. `-d` with `-o -` is rejected. The `-D` workaround must remain while the tool links TableGen components with overlapping options.

## Test/build signals
Signals include output beginning with `#define GET_OP_DEFS_<index>`, skipped rewrites under `--write-if-changed` when content is identical, and depfile creation when `-d` is specified.
