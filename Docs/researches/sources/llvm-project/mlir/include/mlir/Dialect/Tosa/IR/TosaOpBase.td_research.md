# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/TosaOpBase.td

## Purpose
This TableGen file defines common TOSA dialect metadata, attributes, enums, availability interfaces, traits, and base op classes used by concrete TOSA operation definitions.

## Important APIs and Data Structures
`Tosa_Dialect` declares the `tosa` dialect, dependent Tensor and Quant dialects, constant materialization, and default attribute/type parser-printers. Attribute definitions include unary, convolution, matmul, and pad quantization attributes. Builder definitions add quantization-aware builders for convolution, transpose convolution, matmul, avg-pool, negate, pad, and variable ops. Enum attributes model profiles, extensions, levels, specification versions, resize modes, NaN propagation, rounding modes, and block sizes. `Tosa_TargetEnv` stores specification version, level, profiles, and extensions. Availability classes generate query interfaces for profile and extension requirements. Base classes include `Tosa_Op`, elementwise variants, infer-type variants, and `Tosa_ConvOp`.

## Control Flow
TableGen expands these definitions into C++ enums, attributes, op traits, interface declarations, builders, and base classes. Concrete TOSA ops inherit these classes to receive default interfaces, availability handling, shape traits, memory effects, assembly formats, and generated query methods.

## Dependencies
The file includes MLIR attr/type base definitions, enum attributes, op base definitions, side-effect, infer-type, loop-like interfaces, and `TosaInterfaces.td`. It names Tensor and Quant as dependent dialects.

## Integration Points
This is the foundation for `TosaOps.td`, `TosaOps.h`, generated enum/attribute files, availability implementations, and target-environment validation. The profile/extension availability model integrates with `TargetEnv.h` and compliance checks.

## Risks
Changing enum numeric values or mnemonics affects textual IR, bytecode, and compatibility with target metadata. Base class trait changes apply broadly to concrete TOSA ops and can alter verification or optimization behavior. Availability defaults must be interpreted carefully: empty profile/extension lists are not the same as a specific requirement.

## Test and Build Signals
Build signals include successful generation of TOSA enums, attributes, op declarations, and availability interfaces. Test signals should include parser/printer coverage for every attribute, target environment parsing, generated availability queries, and representative concrete op verification through inherited traits.
