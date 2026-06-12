# Research: sources/llvm-project/mlir/tools/mlir-tblgen/OpGenHelpers.h

## Purpose
`OpGenHelpers.h` declares shared helper routines used by MLIR operation-related TableGen generators. It keeps common op selection, Python-name safety, and sharding APIs in one small header.

## Important APIs and Data Structures
- `getRequestedOpDefinitions(const llvm::RecordKeeper &records)`: returns operation definitions filtered by command-line options.
- `isPythonReserved(llvm::StringRef str)`: checks whether a string is a Python keyword or a selected builtin name that generated Python bindings should avoid.
- `shardOpDefinitions(ArrayRef<const llvm::Record *> defs, SmallVectorImpl<ArrayRef<const llvm::Record *>> &shardedDefs)`: divides operation definition records into the configured number of shards.

The header does not declare a class. Its only data dependency is on LLVM TableGen `Record` and `RecordKeeper` plus MLIR support aliases for `ArrayRef` and `SmallVectorImpl`.

## Control Flow
There is no executable control flow in the header. It exposes helper contracts implemented in `OpGenHelpers.cpp`. Consumers call the helpers during generator execution to select records, sanitize Python-facing names, and split work into shards.

## Dependencies
- Includes `mlir/Support/LLVM.h` for MLIR aliases to LLVM container references.
- Includes `llvm/TableGen/Record.h` for `Record` and `RecordKeeper`.
- Includes `<vector>` because `getRequestedOpDefinitions` returns `std::vector<const llvm::Record *>`.

## Integration Points
- Included by generator implementations that operate on ODS `Op` records.
- `OpPythonBindingGen.cpp` includes this header for `isPythonReserved`; op definition generators can use all three helpers.
- Command-line options referenced in comments (`op-include-regex`, `op-exclude-regex`, `op-shard-count`) are registered by the `.cpp` implementation, so users of the header rely on that object being linked.

## Risks
- The header comments define user-visible option names but the header itself does not register them; linking without `OpGenHelpers.cpp` would compile but fail at link time for helper calls and lose option registration.
- `shardOpDefinitions` returns `ArrayRef` slices into the input `defs`, so callers must keep the original vector alive while using `shardedDefs`.
- The Python reserved-name list is implementation-owned; new Python keywords or MLIR binding API names require updates in the `.cpp`.

## Test/Build Signals
- Compile signal: this header should remain lightweight and includable without dragging in full generator internals.
- Link signal: any target using these declarations must link the implementation object.
- Functional signal: op generator tests using include/exclude filters and sharding should exercise these declarations through their implementation.
