# Research: sources/llvm-project/mlir/test/Target/Wasm/function_export_out_of_scope.yaml

## Purpose

This YAML object test provides a malformed WebAssembly binary case for the MLIR Wasm importer. It expects import failure rather than successful MLIR generation.

## Important APIs and Data Structures

The important structures are YAML object sections consumed by `yaml2obj`, WebAssembly header/type/function/export/code section fields, and the `mlir-translate --import-wasm` diagnostic path.

## Control Flow

lit pipes the YAML through `yaml2obj`, feeds the generated object to `mlir-translate --import-wasm`, wraps the command in `not`, and FileCheck matches the expected error text. The checked diagnostic is `trying to export function 42 which is undefined in this scope`.

## Dependencies

Depends on LLVM `yaml2obj`, MLIR Wasm import support, lit shell pipelines, `not`, and FileCheck.

## Integration Points

Located under `mlir/test/Target/Wasm`; it protects importer validation for malformed Wasm objects before they enter MLIR translation pipelines.

## Risks

Binary section offsets and YAML schema fields are brittle. If `yaml2obj` changes diagnostics or accepts formerly invalid input, this test may need adjustment while preserving importer coverage.

## Test and Build Signals

RUN: yaml2obj %s | not mlir-translate --import-wasm -o - 2>&1 | FileCheck %s; 1 expected diagnostic check line.
