# Research: sources/llvm-project/mlir/lib/Dialect/Func/Extensions/CMakeLists.txt

## Purpose
This CMake file defines extension libraries for the Func dialect.

## Important APIs/data structures
Targets include `MLIRFuncInlinerExtension`, `MLIRFuncShardingExtensions`, and `MLIRFuncAllExtensions`. `LLVM_OPTIONAL_SOURCES` lists `AllExtensions.cpp`, `InlinerExtension.cpp`, and `ShardingExtensions.cpp`.

## Control flow
CMake declares separate extension libraries for inlining and sharding, then declares an aggregate all-extensions library that links both.

## Dependencies
The inliner extension links ControlFlow, InferTypeOpInterface, IR, and Func dialect libraries. The sharding extension links Func dialect, IR, and ShardingInterface. The aggregate links the two extension targets.

## Integration points
Downstream tools can link only the extension they need or the aggregate `MLIRFuncAllExtensions` target for all Func extension registration hooks.

## Risks
Extension dependencies must match the interfaces attached in each source file. The aggregate target must stay synchronized with the individual extension set.

## Test/build signals
Building each extension target validates link dependencies. Inliner and sharding interface tests provide behavioral coverage.
