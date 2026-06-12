# Research: sources/llvm-project/mlir/test/lib/Dialect/Test/TestInterfaces.h

## Purpose
This header declares custom Test dialect interfaces and side-effect effects used by generated Test interface code. It provides the public interface include consumed by Test attributes, types, ops, and dialect helpers.

## Important APIs/data structures
The handwritten namespace `mlir::TestEffects` defines `Effect`, an extension of `SideEffects::Effect`, with a CRTP `Base` alias for derived effects. It declares `EffectInstance` as `SideEffects::EffectInstance<Effect>` and defines the concrete effect `Concrete`. The generated `TestOpInterfaces.h.inc` supplies op, attr, and type interface declarations from `TestInterfaces.td`.

## Control flow
There is no runtime control flow in this header. `Effect::classof` is declared here and implemented in `TestInterfaces.cpp`. Generated interface classes use the declarations from the included `.inc` file.

## Dependencies
The file includes `mlir/Interfaces/SideEffectInterfaces.h` and depends on the generated `TestOpInterfaces.h.inc` TableGen output.

## Integration points
`TestInterfaces.h` is included by `TestAttributes.h`, `TestDialect.h`, and `TestOps.h`. The Test side-effect hierarchy is used by `TestEffectOpInterface`, fallback effect interfaces, and side-effect op implementations. Generated interfaces are attached to Test types/attrs/ops through TableGen definitions.

## Risks
The custom effect class hierarchy must match `TestInterfaces.td`, where `TestEffectOpInterface` is based on `::mlir::TestEffects::Effect`. Changing namespaces or class names breaks generated code. New effect subclasses require `Effect::classof` updates.

## Test/build signals
Build signals include successful compilation of generated interface declarations and all users. Runtime signals include correct interface casting, generated method dispatch, and side-effect queries returning `TestEffects::Concrete` instances.
