# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Transforms/Passes.h

## Purpose
Exposes public SPIR-V transformation pass constructors and generated registration declarations.

## Important APIs/data structures
- Includes generated pass declarations with `GEN_PASS_DECL`.
- `GetTargetEnvFn` is a callback type mapping `spirv::ModuleOp` to `spirv::TargetEnvAttr`.
- `createUnifyAliasedResourcePass` constructs the aliased-resource unification pass with an optional target environment callback.
- Includes generated registration code with `GEN_PASS_REGISTRATION`.

## Control flow
Clients include this header, call generated constructors or `createUnifyAliasedResourcePass`, and register passes through generated registration functions.

## Dependencies
Depends on SPIR-V attributes, MLIR pass infrastructure, and generated `Passes.h.inc`.

## Integration points
Used by pass pipelines, tools such as `mlir-opt`, and dialect conversion pipelines targeting SPIR-V.

## Risks
Generated declarations must match `Passes.td` and implementation names. The target environment callback can be null, so implementation code must handle fallback behavior consistently.

## Test/build signals
Build validates generated include availability and constructor signatures. Pass pipeline tests should check all SPIR-V pass options and registration names from `Passes.td`.
