# Research: sources/llvm-project/mlir/test/python/dialects/irdl.py

## Purpose
This test validates IRDL dialect Python bindings for declaring dynamic dialects, operations, types, and attributes, then loading those declarations into the active context.

## Important APIs/data structures
The file uses `dialect`, `operation_`, `type_`, `attribute`, `is_`, `base`, `operands_`, `results_`, `parameters`, `attributes_`, `Variadicity`, `load_dialects`, `DynamicType`, and `DynamicAttr`. It also uses builtin attrs such as `TypeAttr`, `IntegerAttr`, `StringAttr`, and `UnitAttr`.

## Control flow
Each test builds an IRDL module with declaration ops, verifies and dumps it, calls `load_dialects(module)`, then creates or parses operations using the newly loaded dialect entities. Type and attribute tests construct dynamic instances, inspect names, params, and type IDs, then verify operations that consume them.

## Dependencies
The file depends on `mlir.ir`, `mlir.dialects.irdl`, and stderr printing for FileCheck label separation.

## Integration points
It integrates declarative IRDL definitions with runtime dynamic type/attribute registration in the Python context. It also checks that dynamic definitions participate in parsing, printing, and verifier behavior for unregistered-looking operation names that become known after `load_dialects`.

## Risks
The test is sensitive to dynamic dialect registration lifetime within `Context`. TypeID comparisons depend on correct lookup after loading. IRDL textual syntax changes can affect many FileCheck expectations.

## Test/build signals
The lit command captures both stdout and stderr: `%PYTHON %s 2>&1 | FileCheck %s`. Passing output includes dumped `irdl.dialect` definitions, dynamic type/attribute printing, `True`/`False` TypeID checks, and verified dynamic operations.
