# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/TargetEnv.h

## Purpose
This header declares utilities for representing, looking up, verifying, and querying the TOSA target environment.

## Important APIs and Data Structures
`TosaLevel` stores numeric implementation limits such as maximum rank, kernel, stride, scale, log2 size, nesting, tensor-list size, and shape length. `TOSA_LEVEL_EIGHTK` and `TOSA_LEVEL_NONE` provide predefined limit sets. Lookup APIs include `lookupTargetEnv`, `getDefaultTargetEnv`, and `lookupTargetEnvOrDefault`. `TosaSpecificationVersion` wraps the generated `SpecificationVersion` enum and implements draft-aware backwards compatibility. `TargetEnv` wraps `TargetEnvAttr`, verifies target information, exposes spec version and level limits, and checks allowed profiles/extensions.

## Control Flow
Consumers find a `TargetEnvAttr` by walking enclosing symbol-table operations or falling back to defaults. `TargetEnv::createTargetEnvFromAttr` verifies the attribute before constructing a queryable `TargetEnv`. Passes then call `allows`, `allowsAnyOf`, or `allowsAllOf` to gate operation legality by profile or extension, and use version compatibility checks for specification requirements.

## Dependencies
The header includes `TosaOps.h`, LLVM support helpers, and `llvm/ADT/SmallSet.h`. It relies on generated TOSA enums/attributes such as `TargetEnvAttr`, `SpecificationVersion`, `Profile`, `Extension`, and `Level`.

## Integration Points
This file is the bridge between TOSA availability metadata and compiler legality checks. It integrates with symbol attributes on IR containers, operation availability interfaces, and passes that validate or lower TOSA for a particular target.

## Risks
Draft-version compatibility has special rules and can be misapplied if callers compare raw enum values instead of `TosaSpecificationVersion`. Default target environments may hide missing target annotations. Level constants must stay synchronized with the TOSA specification.

## Test and Build Signals
Build signals include successful compilation with generated TOSA attributes/enums. Test signals should cover lookup from enclosing operations, default fallback, invalid target attribute diagnostics, profile/extension allow checks, level limit selection, and draft/released version compatibility.
