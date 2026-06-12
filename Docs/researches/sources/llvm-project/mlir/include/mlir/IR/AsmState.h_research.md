# Research: sources/llvm-project/mlir/include/mlir/IR/AsmState.h

## Purpose

`AsmState.h` declares the state and resource interfaces used by MLIR's textual assembly parser and printer. It allows assembly output to reuse computed printer state and lets dialects or external clients attach non-IR resources to assembly files.

## Important APIs/Data Structures

- `AsmResourceBlob` represents binary resource data with alignment, optional deleter, and mutability tracking.
- `HeapAsmResourceBlob` and `UnmanagedAsmResourceBlob` build owned or externally owned blobs.
- `AsmResourceBuilder` emits bool, string, or blob entries.
- `AsmParsedResourceEntry` parses a resource entry as bool, string, or blob and can emit diagnostics.
- `AsmResourceParser` and `AsmResourcePrinter` are named external resource handlers, with callable adapters.
- `FallbackAsmResourceMap` stores unhandled external resources and can replay them through generated printers.
- `ParserConfig` owns parser configuration, resource parsers, bytecode reader config, and verify-after-parse mode.
- `AsmState` owns printer implementation state, resource printers, dialect resource tracking, printer flags, and optional output location maps.

## Control Flow

During parsing, `ParserConfig` resolves resource parser names from explicitly attached parsers or an optional fallback map. Parsed entries are passed to handlers that validate and consume their values. During printing, `AsmState` attaches resource printers, builds resource entries, and preserves enough computed state to avoid recomputing aliases/resources across print invocations.

Blob ownership flows through move-only `AsmResourceBlob`: heap blobs free through the stored deleter, while unmanaged blobs rely on external lifetime unless a custom deleter is provided.

## Dependencies

The header depends on bytecode reader configuration, operation support and printing flags, MLIR diagnostics/types through included support headers, LLVM map/vector/string containers, and C++ memory/variant utilities.

## Integration Points

This file sits between parser/printer clients, dialect resources, bytecode reading, crash reproducer metadata, and textual MLIR assembly. `AsmState::LocationMap` integrates with tooling that needs source line/column mappings for printed operations.

## Risks

`AsmResourceBlob::getDataAs` is intentionally unsafe and requires callers to know the element type and alignment. `AsmState` cannot be reused after mutating the IR or when printing a parent of the operation used to initialize it. Resource parser/printer names must be unique within their registration maps.

## Test/Build Signals

Signals include assembly parse/print round trips with dialect and external resources, blob ownership and mutability tests, fallback resource preservation tests, bytecode reader configuration coverage, and location-map validation for printed operations.
