# Research: sources/llvm-project/mlir/tools/mlir-pdll/mlir-pdll.cpp

## Purpose
This file implements the `mlir-pdll` frontend. It parses PDLL source, optionally dumps ODS information, and emits either PDLL AST text, generated PDL MLIR, or generated C++ pattern code. It also supports split input, include directories, depfile generation, and write-if-changed output.

## Important APIs/data structures
- `OutputType` selects `AST`, `MLIR`, or `CPP` output.
- `processBuffer` owns parsing and code generation for one buffer/chunk.
- `ods::Context` and `ast::Context` hold imported ODS and parsed AST state.
- `parsePDLLAST`, `codegenPDLLToMLIR`, and `codegenPDLLToCPP` are the main frontend/codegen APIs.
- `createDependencyFile` writes Make/Ninja-style depfiles from included files.
- CLI options include input, `-o`, `-I`, `--dump-ods`, `--split-input-file`, `--output-split-marker`, `-x`, `-d`, `--write-if-changed`, and ignored `-D` macro names.

## Control flow
`main` resets LLVM command-line parsing to avoid TableGen option collisions, declares options, parses arguments, opens input, optionally tracks includes, and processes split input into an in-memory output string. Each chunk is null-terminated if needed, parsed into AST, optionally records included files, optionally dumps ODS to stderr, then emits the requested output form. After processing, the tool writes output unless `--write-if-changed` finds identical content, and always writes the depfile when requested.

## Dependencies
It depends on MLIR file utilities, tool split utilities, PDLL AST/ODS/parser/codegen libraries, MLIR `ModuleOp`, LLVM command-line/source-manager/tool-output/vfs support, and TableGen-linked command-line behavior.

## Integration points
The tool is both a user-facing frontend and a build generator for PDLL patterns. It integrates PDLL parsing with ODS metadata import, MLIR PDL lowering, C++ code generation, include tracking, split-file testing, and build-system depfile semantics.

## Risks
Command-line parser reset and re-registration of ignored `-D` are workarounds for TableGen option collisions; changes to linked components can revive option conflicts. Split processing copies non-null-terminated chunks, so memory behavior matters for parser expectations. Depfile generation requires `-o`; using `-d` with stdout is rejected.

## Test/build signals
Signals include successful output for `-x ast`, `-x mlir`, and `-x cpp`, correct split markers, ODS dump output when requested, write-if-changed preserving timestamps for identical output, and depfile generation listing included files.
