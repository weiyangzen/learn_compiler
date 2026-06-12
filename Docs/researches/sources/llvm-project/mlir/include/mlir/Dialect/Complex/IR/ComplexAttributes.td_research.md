# Research: sources/llvm-project/mlir/include/mlir/Dialect/Complex/IR/ComplexAttributes.td

## Purpose
Defines TableGen attribute metadata for Complex dialect attributes.

## Important APIs/Data Structures
The main definitions are `Complex_Attr` and `Complex_NumberAttr`. `Complex_NumberAttr` is a typed attribute with APFloat real and imaginary parameters, a complex self type, an inferred-context builder from `ComplexType` and doubles, custom assembly format, verifier declaration, and `getValue()` returning `mlir::Complex<APFloat>`.

## Control Flow
TableGen generates storage, parser/printer hooks, verifier declarations, and C++ accessors. The custom builder converts double literals to the element type semantics before constructing the attribute.

## Dependencies
Includes `AttrTypeBase.td`, builtin attribute interfaces, and `ComplexBase.td`.

## Integration Points
Generated classes are included by `Complex.h` and used by `complex.constant` and other code needing first-class complex constants.

## Risks
APFloat conversion and type verification must agree with complex element type semantics. Custom assembly and skipped default builders require implementation support to stay in sync.

## Test/Build Signals
Build signals are generated `ComplexAttributes.*.inc` files. Tests should parse, print, verify, and materialize `#complex.number` attributes for multiple floating element types.
