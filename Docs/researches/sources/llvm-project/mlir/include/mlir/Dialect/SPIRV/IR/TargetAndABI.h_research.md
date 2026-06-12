# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/TargetAndABI.h

## Purpose
Declares target-environment and ABI helper APIs for SPIR-V lowering. It centralizes how passes query allowed versions, capabilities, extensions, resource limits, entry-point ABI attributes, interface variable ABI attributes, and selected execution/addressing/memory models.

## Important APIs/data structures
- `spirv::TargetEnv` wraps `TargetEnvAttr` and caches allowed extensions/capabilities in `SmallSet`s.
- `TargetEnv::allows` overloads answer whether a single extension/capability or any member of a candidate list is supported.
- Attribute-name helpers expose canonical names for interface variable ABI, entry point ABI, loop control, selection control, and target environment.
- Factory/query functions build `InterfaceVarABIAttr`, `EntryPointABIAttr`, default resource limits, and default target environment.
- Lookup functions search enclosing operations for entry point ABI, local workgroup size, and target environment.
- Model selectors derive `AddressingModel`, `ExecutionModel`, and `MemoryModel` from the target environment.

## Control flow
Lowering and validation code generally looks up a `TargetEnvAttr` from the nearest symbol-table context, wraps it in `TargetEnv`, then asks whether operations/types are legal or which ABI details to materialize. If no environment is present, `lookupTargetEnvOrDefault` falls back to a SPIR-V 1.0 shader-capability default.

## Dependencies
The file depends on SPIR-V attributes/enums, `Operation`, LLVM support aliases, and `llvm::SmallSet`. It intentionally exposes attribute-level utilities rather than depending on transform implementation details.

## Integration points
- SPIR-V conversion targets and type converters use `TargetEnv` to decide legality and emulation.
- ABI lowering uses interface-variable and entry-point ABI helpers to create globals, entry points, execution modes, and workgroup metadata.
- Module and pass pipelines use the target environment attribute name to attach/query target constraints.

## Risks
- Missing target environment silently becoming the default can hide configuration errors in pipelines that expect a specific target.
- ABI lookup is based on nearest containing function-like/symbol-table operations, so incorrectly placed attributes can change behavior.
- Model selection can fail; callers must propagate `FailureOr` correctly.

## Test/build signals
Tests should cover default target construction, attribute-name stability, lookup through nested symbol-table/function-like ops, ABI factory round-trips, and target-driven model selection. Build signals include successful compilation of SPIR-V conversion and ABI-lowering passes that include this header.
