# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTIntOps.td

## Purpose
This file defines SMT dialect operations for the SMT-LIB integer theory and integer/bit-vector conversion. It models infinite-precision integer constants, arithmetic, comparisons, absolute value, and `smt.int2bv`.

## Important APIs/Data Structures
`SMTIntOp` prefixes operation mnemonics with `int.`. `IntConstantOp` uses an `APIntAttr` payload and produces `IntType`. `VariadicIntOp` defines commutative variadic integer arithmetic such as `IntAddOp` and `IntMulOp`; `BinaryIntOp` defines binary operations such as subtraction, division, and modulo. `IntPredicate` is an enum attribute with `lt`, `le`, `gt`, and `ge`. `IntCmpOp` returns `BoolType`, and `Int2BVOp` converts an SMT integer to a result bit-vector type.

## Control Flow
The file is declarative. TableGen expands the operation definitions into generated C++ classes, assembly parsing/printing code, and type constraint verification. `IntConstantOp` has custom assembly format and folding. `Int2BVOp` depends on the result type in its assembly format, which gives the target bit-width.

## Dependencies
The file includes the SMT dialect, attributes, and types definitions, plus MLIR enum, op assembly, and side-effect interfaces. It relies on `IntType`, `BoolType`, `BitVectorType`, `APIntAttr`, and generated enum support. The conversion semantics mention Z3 behavior, indicating backend integration expectations even though no backend code is present here.

## Integration Points
The integer ops are included by the generated SMT op set consumed through `SMTOps.h` and are listed in `SMTVisitors.h`. They interoperate with core boolean ops via `IntCmpOp` and with bit-vector ops via `Int2BVOp` and `BV2IntOp` from the bit-vector file. Solver exporters and lowerings must map these operation names and predicates to SMT-LIB integer theory or solver API calls.

## Risks
The main semantic risk is treating SMT `Int` as a fixed-width machine integer; constants and arithmetic are infinite precision. Division and modulo must follow SMT-LIB integer theory, not necessarily target-language division. `Int2BVOp` requires the result type to carry the width, so transformations must preserve or infer that type correctly.

## Test/Build Signals
Build signals include generated enum definitions for `IntPredicate` and generated op classes. Tests should cover parser/printer behavior for integer constants and comparisons, folding of constant integer ops, verifier behavior for operand/result types, and round-trip conversion/export for `int2bv` with explicit result widths.
