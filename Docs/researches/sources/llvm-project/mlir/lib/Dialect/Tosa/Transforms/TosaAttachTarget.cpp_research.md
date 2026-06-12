# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaAttachTarget.cpp

## Purpose

This file implements the `TosaAttachTarget` pass, which attaches a TOSA target environment attribute to a module. The attribute records specification version, level, selected profiles, and selected extensions so later validation or lowering stages can reason about target compliance.

## Important APIs/data structures

- `TosaAttachTarget` derives from generated `TosaAttachTargetBase`.
- Pass options include `profiles`, `extensions`, `specificationVersion`, and `level` from the generated base.
- `symbolizeProfile` and `symbolizeExtension` convert string option values into enum values.
- `ProfileAttr::getAllValues()` and `ExtensionAttr::getAllValues()` provide supported enum lists for diagnostics.
- `TargetEnvAttr::get(...)` creates the target environment attribute.
- `TargetEnv::verifyTargetInformation(...)` validates the attribute before attachment.
- `TargetEnvAttr::name` is the module attribute key.

## Control Flow

`runOnOperation` first parses requested profile strings. Unknown profile names emit an error listing supported profile values and signal pass failure. It repeats the same process for extension strings. After collecting selected values, it builds a `TargetEnvAttr` for the current `ModuleOp`, verifies it, and sets it as a module attribute. Any invalid option or target environment verification failure aborts the pass.

## Dependencies

The source depends on TOSA target environment definitions, generated pass declarations, `ModuleOp`, and MLIR pass support. It also uses LLVM stream/interleave utilities for diagnostics.

## Integration Points

The pass attaches information consumed by TOSA profile-compliance and validation logic. It is built into `MLIRTosaTransforms` and operates at module scope, so pipelines should run it before passes that expect `TargetEnvAttr::name` to exist.

## Risks

- The helper is named `buildUnkownParameterErrorMessage`, with a typo in the function name only; diagnostics are still usable.
- Unknown option handling writes to `llvm::errs()` instead of attaching diagnostics to an operation location, which can make pass-manager reporting less structured.
- If no profiles/extensions are provided, empty vectors are passed through; target verification must decide whether that is valid for the chosen spec version and level.
- The pass overwrites any existing target environment module attribute.

## Test/build signals

Build validation is through `MLIRTosaTransforms`. Runtime tests should cover successful attachment, invalid profile strings, invalid extension strings, and target environment combinations rejected by `TargetEnv::verifyTargetInformation`.
