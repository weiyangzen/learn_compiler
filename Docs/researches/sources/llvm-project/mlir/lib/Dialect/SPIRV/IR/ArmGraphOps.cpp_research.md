# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/ArmGraphOps.cpp

## Purpose

`ArmGraphOps.cpp` implements custom parsing, printing, building, and verification for SPIR-V `SPV_ARM_graph` operations in the MLIR SPIR-V dialect.

## Important APIs/data structures

- `spirv::GraphARMOp::parse()` and `print()` handle symbol names, graph signatures, argument/result attributes, optional attributes, and optional bodies.
- `GraphARMOp::verifyType()` requires at least one result.
- `GraphARMOp::verifyBody()` requires tensor ARM argument/result types, validates entry block arguments, and checks `GraphOutputsARMOp` operands against graph result types.
- `GraphARMOp::build()` creates symbol, graph type, entry-point attribute, and body region.
- `GraphOutputsARMOp::verify()` validates return operand count and types.
- `GraphEntryPointARMOp` provides build, parse, and print support for graph entry points and interface symbols.

## Control Flow

Parsing reads a symbol name, function-style signature, creates a `GraphType`, records it as the function type attribute, attaches argument/result attributes, and parses an optional region. Verification first checks signature shape and tensor ARM typing, then validates non-external body entry arguments, then walks nested `GraphOutputsARMOp` operations to ensure returned values match the graph signature. Entry-point parsing reads a function symbol reference and an optional comma-separated interface list.

## Dependencies

The implementation depends on SPIR-V ops, dialect, enums, types, parsing utilities, MLIR builders and builtin types, operation infrastructure, function interface implementation helpers, and LLVM interleaving utilities.

## Integration Points

These methods back generated SPIR-V ARM graph ODS declarations. They integrate with MLIR symbol tables, callable regions, function signature assembly, and SPIR-V `GraphType`/`TensorArmType`.

## Risks

Graph bodies are optional, so verification must distinguish external declarations from definitions. Signature and block argument mismatches can break callability assumptions. The file assumes ARM graph inputs and outputs are `TensorArmType`; extending the extension model requires coordinated type and verifier changes.

## Test/build signals

Tests should round-trip graph signatures, argument/result attributes, external and non-external graph bodies, graph output type errors, and graph entry-point interfaces. Build signal is successful compilation into `MLIRSPIRVDialect`.
