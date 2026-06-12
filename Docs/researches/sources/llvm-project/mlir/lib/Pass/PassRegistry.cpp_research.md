# Research: sources/llvm-project/mlir/lib/Pass/PassRegistry.cpp

## Purpose
This file implements pass and pass-pipeline registration, pass option parsing/printing, textual pass pipeline parsing, and command-line pass parser helpers.

## Important APIs/data structures
Important globals are managed-static maps for `PassInfo`, `TypeID`, and `PassPipelineInfo`. Key APIs include `registerPass`, `registerPassPipeline`, `printRegisteredPasses`, `PassInfo::lookup`, `PassPipelineInfo::lookup`, `PassOptions::parseFromString`, `parsePassPipeline`, `PassPipelineCLParser`, and `PassNameCLParser`. The local `TextualPipeline` parses nested pipeline syntax.

## Control Flow
Pass registration constructs a temporary pass, validates that it has an argument, stores allocator-backed registry info, and checks TypeID consistency for repeated arguments. Textual pipeline parsing first tokenizes structure around names, parentheses, commas, and option braces, then resolves leaf names to registered passes or pipelines. Adding to a pipeline temporarily forces explicit nesting so parsed text maps exactly to pass-manager structure. Command-line parsers either accept a whole `--pass-pipeline` string or individual pass/pipeline options.

## Dependencies
The file depends on `PassRegistry.h`, pass and pass manager APIs, LLVM command-line support, source managers, memory buffers, `ManagedStatic`, and string utilities.

## Integration Points
MLIR tools use this file for `--pass-pipeline`, pass help output, pass-name filters in IR printing options, and programmatic registration. `PassManagerOptions.cpp` and pass pipeline construction depend on this registry.

## Risks
Pipeline parsing must handle nested braces, quotes, and parentheses correctly; malformed input should point to the right source location. Duplicate pass arguments with different TypeIDs are fatal. Explicit nesting during parsed pipeline addition can turn implicit scheduling mismatches into user-facing errors. Option parsing uses LLVM command-line option machinery and must preserve deterministic printing.

## Test/build signals
Tests should cover duplicate registration behavior, option parsing with quotes/braces/lists, unknown passes, unbalanced pipeline syntax, nested operation pipelines, registered pipeline expansion, command-line parser conflicts, and help text width/ordering. Build validates command-line template specializations for `OpPassManager`.
