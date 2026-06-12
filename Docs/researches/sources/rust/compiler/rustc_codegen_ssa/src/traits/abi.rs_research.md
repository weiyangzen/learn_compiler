# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/abi.rs

## Purpose
This file defines the minimal ABI builder hook needed to retrieve function parameters from the backend IR builder.

## Important APIs/data structures
`AbiBuilderMethods` extends `BackendTypes` and exposes `get_param(index) -> Value`.

## Control flow
There is no implementation logic here. Backend builders implement parameter lookup, and shared codegen calls it when mapping ABI-lowered function inputs to codegen values.

## Dependencies
It depends only on the local `BackendTypes` trait and its associated `Value` type.

## Integration points
`BuilderMethods` inherits `AbiBuilderMethods`, making parameter access available throughout MIR/function codegen. ABI lowering code can rely on the same associated backend value type used by the rest of the builder.

## Risks
The contract is small but sensitive to backend function signature lowering; an incorrect parameter index or mismatched ABI-expanded parameter layout causes broad miscompilation.

## Test/build signals
Signals include backend ABI tests, function-call and argument-passing codegen tests, and cross-backend conformance tests for scalar, aggregate, and indirect parameters.
