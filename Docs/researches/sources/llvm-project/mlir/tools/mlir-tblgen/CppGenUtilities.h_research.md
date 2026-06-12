# Research: sources/llvm-project/mlir/tools/mlir-tblgen/CppGenUtilities.h

## Purpose
`CppGenUtilities.h` declares shared C++ code-generation utilities used by multiple `mlir-tblgen` emitters.

## Important APIs/Data Structures
The exposed function is `emitSummaryAndDescComments`, which accepts an output stream, summary text, description text, and an optional `terminateComment` flag. It emits formatted C++ documentation comments.

## Control Flow
The header contains declarations only. Runtime behavior is in `CppGenUtilities.cpp`.

## Dependencies
It includes `llvm/ADT/StringRef.h` and `llvm/Support/raw_ostream.h` so callers can pass LLVM string views and output streams without additional forward declarations.

## Integration Points
`DialectGen.cpp` and `DialectInterfacesGen.cpp` use this helper for generated class comments. Any generator that needs C++ comment emission can include this header instead of duplicating formatting logic.

## Risks
The API is intentionally narrow. The main risk is broad generated-output churn if the signature or behavior changes, since many TableGen tests compare exact output.

## Test/Build Signals
Compilation of users of this header validates the declaration. Generated dialect/interface declaration tests provide behavioral coverage for the implementation.
