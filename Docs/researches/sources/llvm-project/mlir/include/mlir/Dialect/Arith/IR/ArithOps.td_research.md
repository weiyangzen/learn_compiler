# Research: sources/llvm-project/mlir/include/mlir/Dialect/Arith/IR/ArithOps.td

## Purpose
This is the main TableGen operation definition file for the Arith dialect. It defines the operation hierarchy, type constraints, traits, assembly formats, builders, and documentation for constants, integer arithmetic, floating-point arithmetic, casts, comparisons, and select.

## Important APIs/Data Structures
The file defines reusable op classes such as `Arith_Op`, `Arith_ArithOp`, unary/binary integer and float bases, cast bases, compare bases, and flag-aware integer op bases. Concrete operations include `arith.constant`, `addi`, `addui_extended`, `subi`, `muli`, signed/unsigned division and remainder, ceil/floor division, bitwise and shift ops, float negation/arithmetic/min/max/rem, integer and float casts, `index_cast`, `bitcast`, `cmpi`, `cmpf`, and `arith.select`.

## Control Flow
TableGen expands the class hierarchy into generated C++ op classes and verifiers. Operational control flow is encoded declaratively through traits, type constraints, attributes, and custom assembly formats. Transform and lowering code then matches these generated op classes and their interfaces.

## Dependencies
The file depends on `ArithBase.td`, `ArithOpsInterfaces.td`, core op/type TableGen definitions, and MLIR interfaces for side effects, bytecode, vector unrolling, casts, range/divisibility inference, and type inference. It also relies on generated artifacts configured by the Arith IR CMake file.

## Integration Points
These op definitions are the central integration point for all Arith users. Conversion passes, canonicalization, folding, vector/tensor elementwise behavior, bufferization, value-bounds, integer-range analysis, and target lowerings all depend on the generated operation APIs and verifier constraints.

## Risks
The file encodes many semantic distinctions: signed versus unsigned operations, exact flags, overflow flags, non-negative flags, fast-math flags, rounding modes, poison behavior, and shape constraints. Small changes can affect parser syntax, folding legality, lowering assumptions, and canonicalization. Cast ops and extended-result integer ops are particularly sensitive to bitwidth and vector/tensor element semantics.

## Test/Build Signals
Build success requires generation of `ArithOps.h.inc`, `ArithOps.cpp.inc`, enum files, and attrdefs. Test signals include op parsing/printing, verifier failures for bad types and shapes, constant folding, canonicalization, bytecode round trips, and conversion tests using every major operation family.
