# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/Dialect.h

## Purpose
Declares the Chapter 6 Toy dialect and operation classes by including generated TableGen headers and required MLIR interface definitions.

## Important APIs/data structures
The public declarations come from `toy/Dialect.h.inc` and `toy/Ops.h.inc` under `GET_OP_CLASSES`. Included MLIR interfaces cover bytecode, dialect, symbols, calls, casts, functions, side effects, and Toy shape inference.

## Control flow
No runtime control flow. It organizes declarations for downstream implementation and pass files.

## Dependencies
Depends on generated TableGen outputs and MLIR interface headers matching traits used in `Ops.td`.

## Integration points
Included by Ch6 dialect implementation, MLIR generation, lowering passes, canonicalization, and the compiler driver.

## Risks
Build failures occur if generated includes are missing or if `Ops.td` gains a trait/interface without a matching include here.

## Test/build signals
Compilation of Ch6 sources using Toy ops validates this header.
