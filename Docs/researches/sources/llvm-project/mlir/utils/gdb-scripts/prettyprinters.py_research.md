# Research: sources/llvm-project/mlir/utils/gdb-scripts/prettyprinters.py

## Purpose
`prettyprinters.py` registers GDB pretty printers for core MLIR storage, TypeID, Type, Attribute, OperationName, and Value objects.

## Important APIs and Data Structures
`gdb.printing.RegexpCollectionPrettyPrinter`, `StoragePrinter`, `TupleTypeStoragePrinter`, `FusedLocationStoragePrinter`, `StorageTypeMap`, `get_type_id_printer`, `get_attr_or_type_printer`, `ImplPrinter`, and `gdb.printing.register_pretty_printer`.

## Control Flow
The script defines generic storage printers, specialized tuple/fused-location child iteration over trailing objects, lazily maps TypeID storage addresses to concrete MLIR C++ types, registers known builtin attribute/type classes, and adds regex printers for storage, TypeID, Attribute, Type, OperationName, and Value.

## Dependencies
Depends on GDB's Python API, MLIR debug symbols, exported `TypeID` instances, and C++ type names matching the registered MLIR classes.

## Integration Points
Developers can load this script in GDB to inspect MLIR internals more naturally while debugging compiler crashes or tests.

## Risks
Pretty printers are sensitive to MLIR storage layout, template argument positions, symbol visibility, and type renames. Missing debug symbols or hidden TypeID instances reduce printer coverage.

## Test and Build Signals
In GDB, printing MLIR types/attributes should show concrete storage casts and tuple/fused location children instead of opaque impl pointers.
