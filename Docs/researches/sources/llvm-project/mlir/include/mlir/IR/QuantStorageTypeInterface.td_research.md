# Research: sources/llvm-project/mlir/include/mlir/IR/QuantStorageTypeInterface.td

## Purpose

`QuantStorageTypeInterface.td` defines a TableGen `TypeInterface` for types that can serve as quantization storage types. The interface captures signedness defaults, storage width, quantization bounds, naming, packed sub-byte behavior, and alignment preferences.

## Important APIs/Data Structures

- `def QuantStorageTypeInterface : TypeInterface<"QuantStorageTypeInterface">` is the primary interface definition.
- The interface uses C++ namespace `::mlir`.
- Required methods are:
  - `shouldDefaultToSigned() -> bool`
  - `getStorageWidth() -> unsigned`
  - `getDefaultMinimum(bool isSigned) -> int64_t`
  - `getDefaultMaximum(bool isSigned) -> int64_t`
  - `getStorageTypeName(bool isSigned) -> std::string`
  - `isPacked() -> bool`
  - `getLogicalBitWidth() -> unsigned`
  - `getElementsPerByte() -> unsigned`
  - `getPreferredAlignmentBytes() -> std::optional<unsigned>`

## Control Flow

The file is declarative TableGen input. MLIR TableGen generates C++ interface declarations/definitions consumed by `QuantStorageTypeInterface.h.inc`. Concrete type classes implement the listed methods. Runtime users query the interface on a `Type` and call these methods to derive quantization storage behavior.

## Dependencies

The file includes `mlir/IR/OpBase.td`, which supplies the `TypeInterface` TableGen machinery. The generated C++ depends on MLIR type-interface support and C++ standard types such as `std::string` and `std::optional`.

## Integration Points

- Quant dialect or quantization-related type definitions can implement this interface.
- Quantization logic can use it to compute signedness defaults, legal min/max ranges, packed layout properties, byte packing density, and alignment.
- The C++ wrapper header exposes generated declarations to consumers.

## Risks

- All methods are interface methods without defaults, so each implementing type must provide consistent behavior.
- Packed storage types must keep `getStorageWidth`, `getLogicalBitWidth`, and `getElementsPerByte` coherent.
- Signedness-dependent min/max/name behavior can diverge if implementations interpret `isSigned` inconsistently.
- Alignment is optional, so callers must handle absence.

## Test/Build Signals

This TableGen file is guarded by `MLIR_IR_QUANTSTORAGETYPEINTERFACE`. Build signals include successful generation of `QuantStorageTypeInterface.h.inc` and compilation of implementing types. Tests should query representative signed, unsigned, floating, and packed/sub-byte storage types and validate width, range, name, packing, elements-per-byte, and alignment results.
