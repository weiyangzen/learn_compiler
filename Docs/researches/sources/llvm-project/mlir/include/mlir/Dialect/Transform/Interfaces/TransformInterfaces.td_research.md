# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Interfaces/TransformInterfaces.td

## Purpose
Declares Transform dialect TableGen interfaces for transform ops, normal-form attrs, normal-form-checked ops, transform handle/param/value types, and pattern/type-conversion descriptors.

## Important APIs/data structures
`TransformOpInterface` defines `apply` and `allowsRepeatedHandleOperands`. `NormalFormAttrInterface` defines `checkOperation`. `NormalFormCheckedOpInterface` collects normal forms and verifies payload. Type interfaces include `TransformHandleTypeInterface`, `TransformParamTypeInterface`, and `TransformValueHandleTypeInterface`. Native traits include functional style, transform-each, navigation, param-producer, and tracking-listener reporting. Descriptor interfaces include payload replacement, pattern descriptors, type converter builders, and conversion pattern descriptors.

## Control flow
Generated interface methods route transform execution to op implementations. Interface verifiers call C++ helpers in `TransformInterfaces.h` to validate op structure, normal-form lists, and payload constraints.

## Dependencies
Includes `OpBase.td` and relies on C++ helpers declared in `TransformInterfaces.h`. Generated outputs are split into op, type, and attr interface includes by CMake.

## Integration points
All core and extension Transform dialect ops use these interfaces for interpreter integration, memory effects, pattern population, conversion pattern construction, and payload replacement tracking.

## Risks
Default implementations can hide incomplete semantics if ops declare interfaces but fail to provide meaningful behavior. Interface signature changes affect all generated transform operations and extensions.

## Test/build signals
TableGen generation of op/type/attr interfaces is the first signal. Interface verifier tests should cover wrong transform op structure, unsupported payload associations, bad normal-form lists, and descriptor ops in pattern/conversion regions.
