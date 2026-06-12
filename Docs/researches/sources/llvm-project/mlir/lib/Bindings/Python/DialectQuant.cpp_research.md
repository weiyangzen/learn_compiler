# Research: sources/llvm-project/mlir/lib/Bindings/Python/DialectQuant.cpp

## Purpose
`DialectQuant.cpp` exposes quantization dialect types and utility methods to Python. It binds the quantized type hierarchy, constructors for concrete quantization schemes, casting helpers between expressed/storage/quantized forms, and scalar/vector quantization parameters.

## Important APIs/data structures
- `QuantizedType` provides shared properties and methods: default integer min/max, expressed/storage type accessors, flags, signedness, storage range/width, compatibility checks, quantized element type, and cast helpers.
- `AnyQuantizedType`, `UniformQuantizedType`, `UniformQuantizedPerAxisType`, `UniformQuantizedSubChannelType`, and `CalibratedQuantizedType` subclass `QuantizedType`.
- Uniform types expose scale, zero point, quantized dimension, fixed-point predicates, block sizes, dense scale/zero-point attributes, and calibration bounds.
- `QuantizedType.FLAG_SIGNED` is installed as a Python class attribute from the C API.

## Control Flow
The module binds the base class, installs the signed flag constant, then binds concrete subclasses. Constructors translate Python values/vectors/attributes into C API calls. Per-axis construction explicitly checks that scale and zero-point vectors have equal length. Cast helpers call C APIs and throw `TypeError` when the returned type handle is null.

## Dependencies
- `mlir-c/Dialect/Quant.h` supplies quantization C APIs.
- `mlir-c/IR.h` supplies type handles.
- `IRCore.h` and `IRAttributes.h` provide Python wrappers for types and dense attributes.
- Nanobind adaptors provide `DefaultingPyMlirContext` and conversion of Python containers.

## Integration Points
The bindings are used by Python code constructing quantized tensor/scalar types and by generic type downcasting. They integrate with dense attribute bindings for sub-channel scales/zero-points and with MLIR's quant dialect parser/printer.

## Risks
- Most constructors do not perform full semantic validation in the wrapper; invalid storage ranges, scales, dimensions, or block sizes depend on C API/dialect verification.
- `UniformQuantizedSubChannelType.get` passes `blockSizes.size()` as the dimension count and assumes `quantizedDimensions` has matching length; the wrapper does not check this.
- Cast helpers throw generic `TypeError` on null results, so diagnostics are less detailed than checked constructors.
- Context arguments can be redundant with input types and should be kept consistent.

## Test/build signals
Tests should cover all constructors, signed flag behavior, default min/max utilities, cast success/failure, per-axis vector length mismatch, sub-channel property extraction, and parsing/printing quantized types. Build failures indicate Quant C API signature drift.
