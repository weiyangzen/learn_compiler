# Research: sources/llvm-project/mlir/lib/Dialect/SMT/IR/SMTAttributes.cpp

## Purpose

`SMTAttributes.cpp` implements custom SMT dialect attributes, primarily `BitVectorAttr`. It provides verification, SMT-LIB-style string conversion, checked construction from strings and integers, and custom assembly parsing/printing.

## Important APIs/data structures

- `BitVectorAttr::verify()` rejects zero-width bit-vectors.
- `BitVectorAttr::getValueAsString()` prints `#x...` or `#b...` strings while preserving leading zeros.
- `parseBitVectorString()` parses SMT-LIB bit-vector strings into `APInt`.
- `BitVectorAttr::get()` and `getChecked()` construct from SMT-LIB strings or `uint64_t` plus width.
- `BitVectorAttr::parse()` and `print()` implement the MLIR assembly form used with an explicit `BitVectorType`.

## Control Flow

String construction first validates the leading `#`, dispatches on binary or hexadecimal prefix, and constructs an `APInt` with width derived from digit count. Integer construction checks width and, for checked `uint64_t` values, ensures the value fits the requested width. Assembly parsing reads an integer payload and uses the provided `BitVectorType` to extend or truncate the parsed APInt only when doing so is semantically safe.

## Dependencies

The implementation depends on SMT dialect and type headers, MLIR builders, dialect assembly infrastructure, and LLVM `APInt`, `StringRef`, `Twine`, and `TypeSwitch` support.

## Integration Points

`BitVectorAttr` is consumed by `smt.bv.constant`, by `SMTDialect::materializeConstant()`, and by SMT operation assembly formats that use quantified attributes with explicit bit-vector types. The generated SMT attribute declarations are included through `SMTAttributes.h`.

## Risks

Leading zeros are semantically important because they encode bit-width; dropping them would change attribute type. Parser truncation must not discard significant bits. The string parser assumes SMT-LIB formatting, and unchecked `get()` asserts rather than recovering on invalid strings.

## Test/build signals

Tests should cover binary and hexadecimal parsing, leading-zero preservation, checked construction failures for width or overflow, signed and unsigned integer assembly cases, and round-trip printing of bit-vector constants. Build signal is successful compilation into `MLIRSMT`.
