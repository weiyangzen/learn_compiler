# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTBitVectorOps.td

## Purpose
This TableGen file defines the SMT dialect operations for fixed-size bit-vector constants, bitwise operations, arithmetic operations, comparisons, extraction/concatenation/repetition, and conversions from bit-vectors to SMT integers. The operation names are rooted under the `smt.bv.` namespace except for `smt.bv2int`, which is a cross-theory conversion op.

## Important APIs/Data Structures
The file introduces `SMTBVOp`, a local operation base class that prefixes mnemonics with `bv.` and binds them to `SMTDialect`. `BVConstantOp` uses `BitVectorAttr` and derives its result type from the attribute. `BVArithmeticOrBitwiseOp`, `BinaryBVOp`, and `UnaryBVOp` centralize the common `Pure` and `SameOperandsAndResultType` contracts for the arithmetic and bitwise families. `BVCmpPredicate` is an `I64EnumAttr` with signed and unsigned predicates (`slt`, `sle`, `sgt`, `sge`, `ult`, `ule`, `ugt`, `uge`). `ConcatOp`, `ExtractOp`, `RepeatOp`, and `BV2IntOp` cover structural and conversion operations.

## Control Flow
There is no runtime control flow in this file; it is declarative TableGen input. During MLIR build generation, the classes expand into generated C++ op classes, parsers/printers, builders, verifiers, and interface declarations. Operand/result constraints are enforced by generated verifiers plus custom verifier declarations where present. `RepeatOp` has custom assembly and a builder taking a repeat count and input value; `ExtractOp` verifies bit-range consistency; `ConcatOp` infers the result bit-vector width from operands.

## Dependencies
The file includes SMT dialect, SMT attributes, and SMT types definitions, plus MLIR enum attributes, op assembly interface, infer type interface, and side-effect interfaces. It relies on `BitVectorType`, `IntType`, `BoolType`, `BitVectorAttr`, and generated enum support. Some behavior is declared here but implemented in generated or C++ implementation files outside this work item, such as folding, type inference, custom assembly, and custom verification.

## Integration Points
These ops integrate with `SMTOps.h` through the generated `SMT.h.inc` op declarations and with `SMTVisitors.h`, which lists all bit-vector ops in the generic SMT op visitor. The dialect's constant materializer can use constant-like bit-vector ops. Exporters to SMT-LIB or solver backends map these ops to the SMT-LIB fixed-size bit-vector theory, while conversions connect to the integer theory through `smt.bv2int`.

## Risks
The most sensitive behavior is width handling: constants must preserve attribute width, concatenation must sum operand widths, extraction must enforce a valid low bit and result width, and repeat must avoid zero or inconsistent counts. Signed and unsigned comparison predicates are easy to confuse because they share operand/result shapes. Division and remainder semantics depend on SMT-LIB bit-vector rules and should not be rewritten as ordinary machine arithmetic without matching edge-case behavior.

## Test/Build Signals
Build signals are generated op declarations, enum declarations for `BVCmpPredicate`, and successful TableGen emission for infer-type and op-asm interfaces. Useful tests include parsing/printing examples for each custom format, verifier failures for invalid extract/repeat widths, folding of constants, and conversion/export tests that compare emitted SMT-LIB operators against expected names and signedness.
