# Research: sources/llvm-project/mlir/test/python/integration/dialects/bf.py

## Purpose

`bf.py` implements and tests a small Brainfuck-like custom dialect in Python, lowers it to LLVM dialect operations, and JIT-executes sample programs.

## Important APIs/Data Structures

It defines `BfDialect`, `PtrType`, operations `NextOp`, `PrevOp`, `IncOp`, `DecOp`, `InputOp`, `OutputOp`, `WhileOp`, `YieldOp`, and `MainOp`. It uses `parse`, `convert_bf_to_llvm`, `apply_patterns_and_fold_greedily`, `PassManager`, `ExecutionEngine`, and LLVM/SCF/func dialect builders.

## Control Flow

`parse` converts source characters into nested BF operations. `convert_bf_to_llvm` rewrites each custom op to lower-level LLVM/SCF/func operations. `execute` builds a module, applies conversion patterns and lowering passes, creates an execution engine, and runs the generated program. The bottom-level tests run several BF snippets.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.ext`, `mlir.rewrite`, `mlir.passmanager`, `mlir.execution_engine`, dialects `llvm`, `scf`, `func`, and `functools.partial`.

## Integration Points

This file demonstrates the full Python extension path: define a dialect, parse a source language, rewrite to lower dialects, run pass pipelines, and execute through the JIT.

## Risks

The parser and lowering are hand-written, so insertion-point and region handling are fragile. JIT execution depends on host support and runtime symbol availability. Rewriter patterns must keep BF pointer/value semantics intact.

## Test/Build Signals

The lit run requires `host-supports-jit` and captures stdout/stderr through FileCheck. Expected output from executed BF programs is the primary integration signal.
