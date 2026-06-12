# Research: sources/llvm-project/mlir/lib/Conversion/TosaToSPIRVTosa/TosaToSPIRVTosa.cpp

## Purpose
This file implements conversion patterns that wrap TOSA function bodies into SPIR-V Graph/TOSA constructs, primarily converting `func.func` to `spirv.module` plus `spirv.ARM.Graph` and `func.return` to graph outputs.

## Important APIs/data structures
The key patterns are `FuncGraphConvert` and `ReturnGraphOutputConvert`. It uses `SPIRVTypeConverter`, `spirv::TargetEnvAttr`, `spirv::ModuleOp`, `spirv::GraphARMOp`, `spirv::GraphOutputsARMOp`, `GraphType`, and `spirv::InterfaceVarABIAttr`. The source-side ABI compatibility attribute is named `grapharm.interface_var_abi`.

## Control Flow
`FuncGraphConvert` creates a new SPIR-V module with logical addressing and Vulkan memory model, attaches target environment, converts function signature types, creates an entry-point `GraphARMOp`, copies non-structural function attributes, inlines the function body into the graph, converts region types, normalizes argument/result ABI attributes, and erases the original function. `ReturnGraphOutputConvert` replaces `func.return` with `spirv.ARM.GraphOutputs`.

## Dependencies
The file depends on Func, SPIR-V IR, dialect conversion, and LLVM STL helpers.

## Integration Points
`TosaToSPIRVTosaPass.cpp` supplies the target environment and type converter, then installs these patterns. ABI attribute normalization bridges source-side annotations with canonical SPIR-V interface variable ABI metadata.

## Risks
Function attribute copying must avoid structural attributes that belong to the old function form. ABI defaults assign descriptor set zero and monotonically increasing bindings, which may not match external interface requirements unless annotated.

## Test/build signals
Tests should inspect creation of `_spirv_tosa_<function>` modules, graph entry point attributes, copied custom attributes, argument/result ABI normalization, converted return operations, and removal of the original `func.func`.
