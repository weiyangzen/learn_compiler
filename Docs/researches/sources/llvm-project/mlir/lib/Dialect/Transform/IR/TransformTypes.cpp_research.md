# Research: sources/llvm-project/mlir/lib/Dialect/Transform/IR/TransformTypes.cpp

## Purpose
This file registers and implements Transform dialect types. Its main responsibility is payload validation: each transform handle, value handle, or parameter type checks whether mapped payload entities satisfy the constraints implied by the type.

## Important APIs/data structures
- `TransformDialect::initializeTypes()` registers the generated type list through `addTypesChecked`.
- `TransformHandleTypeInterface`, `TransformValueHandleTypeInterface`, and `TransformParamTypeInterface` drive type-specific payload checking.
- Implemented type payload checks include `AffineMapParamType`, `AnyOpType`, `AnyValueType`, `OperationType`, `AnyParamType`, `NormalizedOpType`, `ParamType`, and `TypeParamType`.
- `NormalizedOpType` uses `NormalFormCheckedOpInterface` and `NormalFormAttrInterface` to avoid repeated checks when payload ops already record checked normal forms.
- `ParamType::verify` restricts integer parameter element types to integer widths of 64 bits or less.

## Control flow
- Generated ODS type declarations are included, then `initializeTypes` registers all Transform dialect types.
- Each `checkPayload` implementation iterates over mapped operations, values, or attributes and returns a `DiagnosedSilenceableFailure`.
- `OperationType` constructs an `OperationName` from the stored name and compares every payload op name.
- `NormalizedOpType` filters out operations that already advertise all required normal forms, then calls shared normal-form checking.
- Parameter types verify attribute shape: affine-map params require `AffineMapAttr`, integer params require matching `IntegerAttr` type, and type params require `TypeAttr`.

## Dependencies
- Transform dialect type and dialect headers.
- Transform interface helpers for normal-form checking.
- MLIR builders, builtin types, dialect implementation, op implementation, and generic type support.
- LLVM `TypeSwitch` and compiler support utilities.
- Generated implementation from `mlir/Dialect/Transform/IR/TransformTypes.cpp.inc`.

## Integration points
- `TransformState::setPayloadOps`, `setPayloadValues`, and `setParams` call these interfaces before committing mappings.
- Transform op result updates and block argument mappings depend on these checks to reject incompatible payload associations early.
- Normal-form utilities are shared with `TransformInterfaces.cpp`.

## Risks
- Type checks are runtime contract enforcement for Transform IR; missing or overly broad checks can allow later transform ops to operate on incompatible payloads.
- `NormalizedOpType` assumes `NormalFormCheckedOpInterface` reports all relevant forms correctly; stale normal-form metadata would skip needed validation.
- `ParamType` only supports integer widths up to 64 bits, which is a deliberate limitation that can reject wider integer attributes.

## Test/build signals
- Build signal is successful compilation of the Transform dialect IR library and generated type definitions.
- Tests should cover valid and invalid operation handle names, affine-map/type/integer parameter payloads, normalized op duplicate form verification, and typed parameter mismatch diagnostics.
