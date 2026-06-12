# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Transforms/LowerABIAttributesPass.cpp

## Purpose
This file implements lowering from high-level SPIR-V ABI attributes to concrete SPIR-V module constructs: global variables, entry point ops, execution mode ops, and void-style shader entry signatures.

## Important APIs/data structures
Key helpers are `createGlobalVarForEntryPointArgument`, `createGlobalVarForGraphEntryPoint`, `getInterfaceVariables`, and `lowerEntryPointABIAttr`. Conversion patterns `ProcessInterfaceVarABI` and `ProcessGraphInterfaceVarABI` rewrite `spirv::FuncOp` and `spirv::GraphARMOp`. The pass uses `SPIRVTypeConverter` and `spirv::InterfaceVarABIAttr`/`EntryPointABIAttr`.

## Control flow
The pass requires a target environment, builds a SPIR-V type converter, and adds pointer bitcast source materialization. Function ABI conversion creates global variables for each ABI-decorated argument, inserts address/access/load sequences for scalar/vector arguments, remaps body arguments, and changes the function signature to no inputs/results. Graph ABI conversion creates globals for args/results and emits `GraphEntryPointARMOp`. After conversion, the pass scans remaining functions with entry-point ABI attributes and emits `EntryPointOp` plus allowed `ExecutionModeOp`s, removing consumed attribute fields.

## Dependencies
Dependencies include SPIR-V attributes, dialect, enums, ops, target/ABI helpers, SPIR-V conversion utilities, layout utilities, builtin attributes, dialect conversion, and LLVM formatting.

## Integration points
This pass is a core shader ABI bridge between conversion pipelines and SPIR-V module emission. It depends on target env capabilities for execution model and execution modes, and on layout utilities for buffer-like argument structs.

## Risks
Non-entry point functions with interface attributes are not handled. `getInterfaceVariables` only walks the entry function body, not the full call graph. Scalar/vector arguments require a storage class in ABI info. Missing target env is fatal. Some execution modes remain as residual ABI attrs if not allowed.

## Test/build signals
Tests should verify generated globals, descriptor set/binding propagation, scalar/vector load remapping, sampled image handling, graph entry lowering, entry point interface collection for SPIR-V 1.3 versus 1.4 behavior, and partial retention of unsupported execution modes.
