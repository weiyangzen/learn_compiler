# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/exception.ll

## Purpose
This test validates import of LLVM exception-handling constructs into MLIR LLVM dialect.

## Important APIs/Data Structures
It covers `invoke`, `landingpad`, personality functions, cleanup/catch/filter clauses, phi values across normal and exceptional edges, vararg calls, dominance-sensitive landingpad use, debug locations on EH operations, zero filters, and mixed filter/catch clauses.

## Control Flow
Functions use invokes with normal and unwind destinations, landingpad blocks, resume/return paths, and phi merges. Some sections stress complex phi wiring and dominance when landingpad results feed later calls.

## Dependencies
It depends on `mlir-translate -import-llvm -split-input-file`, FileCheck, and LLVM dialect support for EH operations and attributes.

## Integration Points
Exception import connects CFG conversion, call/invoke import, personality symbol references, and aggregate landingpad value handling. It is important for C++ and other exception-using frontend IR.

## Risks
EH control flow is sensitive to successor ordering, operand types, and landingpad clause order. Incorrect phi conversion on exceptional paths can produce verifier failures or wrong runtime semantics.

## Test/Build Signals
Passing FileCheck output shows imported invokes, landingpads, personality references, and exceptional block arguments match the expected MLIR.
