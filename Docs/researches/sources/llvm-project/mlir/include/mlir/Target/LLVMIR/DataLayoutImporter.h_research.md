# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/DataLayoutImporter.h

## Purpose
Declares a parser/importer that converts LLVM `DataLayout` strings into MLIR DLTI data layout entries on operations and LLVM functions.

## Important APIs/Data Structures
`LLVM::detail::DataLayoutImporter` stores an `MLIRContext *`, `MapVector<DataLayoutEntryKey, DataLayoutEntryInterface>`, optional alloca address space, and pointer bitwidths. Public APIs include `translateDataLayout(const llvm::DataLayout &, Operation *)`, `getDataLayout()`, `getAllocaAddrSpace()`, `getPointerBitwidth()`, and `hasPointerBitwidth()`. Private helpers parse alpha prefixes, integers, integer lists, alignments, pointer alignments, endian/mangling/stack/native-int entries, and address spaces.

## Control Flow
The importer tokenizes LLVM data-layout components, dispatches by prefix, builds DLTI entries, records pointer address-space properties, and finally attaches or returns a `DataLayoutSpecInterface`.

## Dependencies
Depends on LLVM data layout concepts, MLIR LLVM pointer types, builtin attributes, data layout interfaces, and `MapVector` for deterministic entry storage.

## Integration Points
Integrated by LLVM IR import and target transform passes that derive MLIR data layout attributes from LLVM modules or target machines.

## Risks
LLVM data-layout grammar is compact and target-specific; parser gaps can drop semantics or reject valid layouts. Pointer address-space defaults and alloca address-space handling are high-impact for lowering correctness.

## Test/Build Signals
Signals include import tests for representative LLVM data layouts, target-to-data-layout pass tests, pointer bitwidth queries, and round-trip checks against LLVM `DataLayout` expectations.
