# Research: sources/llvm-project/mlir/test/python/dialects/async_dialect.py

## Purpose
This Python test verifies async dialect operation construction and pass pipeline registration from Python.

## Important APIs/Data Structures
It imports core IR bindings, `arith`, `mlir.dialects.async_dialect`, async dialect passes, and `PassManager`. Covered APIs are `async_dialect.create_group` and `PassManager.parse("any(async-to-async-runtime)")`.

## Control Flow
`testCreateGroupOp` builds an i32 constant and creates an async group, then prints the module. `testAsyncPass` parses an async pass pipeline in a context and prints `SUCCESS`.

## Dependencies
The file depends on async dialect Python bindings, async pass registration, arith bindings, pass manager bindings, and FileCheck.

## Integration Points
This test connects Python operation builders with pass registration for the async dialect. It ensures both IR construction and pass lookup are available to Python users.

## Risks
The op check currently matches generic operation syntax for both arith constant and async create group, so it is robust to custom printer differences but less specific about high-level builder behavior.

## Test/Build Signals
The run line is `%PYTHON %s | FileCheck %s`. Passing means async group construction and async-to-runtime pass parsing work from Python.
