# Research: sources/llvm-project/polly/lib/External/isl/include/isl/cpp-checked-conversion.h

## Purpose
`cpp-checked-conversion.h` provides generated C++ helper functions for converting between default isl C++ binding objects and checked-binding objects.

## Important APIs/Data Structures
The file defines overloaded `check()` and `uncheck()` functions in namespace `isl`. Each function copies the input object and wraps it with either `checked::manage()` or default `manage()`. It covers affine objects, AST builds/expressions/nodes and subclasses, basic sets/maps, ids, maps, multi objects, point, piecewise affine objects, schedules and schedule-node subclasses, sets/spaces, flow/access objects, unions, values, and lists.

## Control Flow
Each conversion is a simple value-copy path: call `obj.copy()`, manage the raw copy in the target binding namespace, and for subclasses call `.as<...>()` to refine the static type. There is no branching.

## Dependencies
It includes `<isl/cpp.h>` and `<isl/cpp-checked.h>`. It depends on both binding layers exposing compatible `copy()`, `manage()`, and `as<T>()` APIs for every listed type.

## Integration Points
This header is used by C++ clients that mix checked and unchecked isl bindings. It is also a generated artifact tied to binding generation, so its type list must track the generated C++ API surface.

## Risks
Conversions allocate/copy rather than move, so heavy use can add reference-count or allocation overhead. If generated binding classes change names or subclass relationships, the corresponding `.as<...>()` chains can fail to compile. Inline non-`static` free functions in a header may also rely on modern C++ inline rules and include discipline.

## Test/Build Signals
The primary signal is successful compilation of C++ code including both binding headers and converting every listed type. Runtime tests should verify checked and unchecked objects remain valid after conversion and preserve subclass identity.
