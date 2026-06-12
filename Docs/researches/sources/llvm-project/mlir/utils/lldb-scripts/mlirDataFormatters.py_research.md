# Research: sources/llvm-project/mlir/utils/lldb-scripts/mlirDataFormatters.py

## Purpose
This script registers LLDB summary and synthetic-child formatters for common MLIR C++ runtime types, making attributes, types, operations, ranges, blocks, and values easier to inspect.

## Important APIs/Data Structures
`ComputedTypeIDMap` discovers MLIR TypeID globals and maps them to LLDB types. Synthetic providers include `AttrTypeSynthProvider`, `BlockSynthProvider`, `OperationSynthProvider`, `DirectRangeSynthProvider`, `InDirectRangeSynthProvider`, `IPListRangeSynthProvider`, and `ValueSynthProvider`. Summary providers include `AttrTypeSummaryProvider`, `OperationSummaryProvider`, and `ValueSummaryProvider`.

## Control Flow
`__lldb_init_module()` creates and enables the `mlir` type category, then registers callback matchers and exact type matchers. Providers use LLDB expression paths, child lookup, pointer casts, and MLIR `debug_*` helper methods to expose logical children.

## Dependencies
Depends on LLDB's Python API and `re`. It assumes debug information and MLIR debug helper methods are available in the target process.

## Integration Points
Loaded with LLDB `command script import`. It integrates with LLDB's type-category formatter system and MLIR C++ types such as `mlir::Attribute`, `mlir::Type`, `mlir::Operation`, `mlir::Value`, and range/list wrapper types.

## Risks
Formatters are tightly coupled to MLIR private storage layout and helper method names. Duplicate dictionary keys in `builtin_attr_type_mnemonics` mean one `mlir::IntegerAttr` mnemonic overwrites another. IPList traversal can be expensive or unsafe if list links are corrupt.

## Test/Build Signals
Signals include successful import, an enabled `mlir` type category, and readable summaries in LLDB for MLIR objects. Robust validation requires debugging an MLIR binary with symbols and inspecting representative attributes, operations, values, and ranges.
