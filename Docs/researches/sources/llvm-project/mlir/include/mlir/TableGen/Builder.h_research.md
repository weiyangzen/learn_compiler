# Research: sources/llvm-project/mlir/include/mlir/TableGen/Builder.h

## Purpose
This header declares a wrapper for builder definitions in MLIR TableGen records.

## Important APIs/Data Structures
`Builder` wraps a TableGen builder record and source locations. Nested `Builder::Parameter` exposes C++ type, optional name, and optional default value. `Builder` exposes `getParameters`, optional body text through `getBody`, and optional deprecation message through `getDeprecatedMessage`.

## Control Flow
Op, attribute, and type generators read builder records into `Builder` objects. They emit method declarations from parameter metadata and method definitions from optional body code. Deprecated builder metadata can produce compiler attributes or diagnostics in generated code.

## Dependencies
It depends on `LLVM.h`, LLVM arrays, small vectors, strings, and TableGen `Init`, `Record`, and `SMLoc`.

## Integration Points
`Operator`, `AttrOrTypeDef`, and code emission backends use this wrapper when generating default and custom builders.

## Risks
Builder bodies and default values are raw C++ snippets from TableGen and are not type checked until generated C++ compilation. Optional parameter names affect declaration generation. Source locations should be preserved for useful TableGen diagnostics.

## Test/Build Signals
Tests should generate builders with named and unnamed parameters, defaults, custom bodies, deprecated messages, and invalid snippets that report useful source locations.
