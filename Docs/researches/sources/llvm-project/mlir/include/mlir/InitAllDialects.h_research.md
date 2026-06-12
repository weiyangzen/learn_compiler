# Research: sources/llvm-project/mlir/include/mlir/InitAllDialects.h

## Purpose
Declares helper functions for registering all MLIR dialects with a dialect registry or context.

## Important APIs and Data Structures
`registerAllDialects(DialectRegistry &registry)` appends all dialect registrations to a registry. `registerAllDialects(MLIRContext &context)` appends them to the registry held by an existing context.

## Control Flow
This header only declares the helpers. Implementations aggregate per-dialect registration routines elsewhere and apply them to the provided registry or context.

## Dependencies
Forward declares `DialectRegistry` and `MLIRContext`; no local includes are required.

## Integration Points
Command-line tools, tests, and broad-purpose frontends use this helper when they intentionally want every dialect available.

## Risks
Registering all dialects increases binary dependencies and startup/registration scope. Production compilers often prefer targeted dialect registration.

## Test and Build Signals
Build signal is linkage against the implementation that knows all dialects. Tests should create a registry/context, call the helper, and parse or create operations from representative registered dialects.
