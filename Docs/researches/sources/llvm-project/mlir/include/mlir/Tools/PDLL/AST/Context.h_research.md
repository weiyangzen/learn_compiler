# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/AST/Context.h

## Purpose
Declares the owning context for PDLL AST allocation, type uniquing, diagnostics, and access to the ODS context.

## Important APIs/Data Structures
`pdll::ast::Context` owns a `DiagnosticEngine`, references an `ods::Context`, owns a `BumpPtrAllocator`, and owns a `StorageUniquer` for AST types. Copying is disabled. Accessors expose allocator, type uniquer, ODS context, and diagnostic engine.

## Control Flow
PDLL parsing/semantic code creates one context tied to ODS metadata, allocates AST nodes from the bump allocator, uniques AST types through `StorageUniquer`, and reports errors through the embedded diagnostic engine.

## Dependencies
Depends on MLIR `StorageUniquer`, PDLL AST diagnostics, LLVM bump allocator, and PDLL ODS context forward declaration.

## Integration Points
Integrated by PDLL parser, semantic analyzer, AST nodes/types, and tools that compile PDLL patterns into MLIR rewrite infrastructure.

## Risks
The context owns allocation lifetime for AST constructs; using AST objects beyond the context lifetime is invalid. Shared ODS context is referenced, not owned, so caller lifetime matters.

## Test/Build Signals
Signals include PDLL parser/sema tests, diagnostic handling tests, AST type uniquing tests, and leak/lifetime checks in tooling.
