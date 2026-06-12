# Research: sources/llvm-project/mlir/tools/mlir-parser-fuzzer/bytecode/mlir-bytecode-parser-fuzzer.cpp

## Purpose
This fuzzer entry point feeds null-terminated MLIR bytecode-looking inputs into the MLIR parser to find bytecode parser crashes.

## Important APIs/data structures
- `LLVMFuzzerTestOneInput` is the libFuzzer-compatible input callback.
- `llvm::StringRef` wraps the input without the final null byte.
- `MLIRContext` is configured with unregistered dialects allowed.
- A diagnostic handler is registered to suppress exit-like diagnostic behavior.
- `parseSourceString<ModuleOp>` performs the parse attempt.

## Control flow
The callback rejects inputs of size one or less, non-null-terminated inputs, and inputs not starting with the bytecode magic prefix `ML\xefR`. Accepted inputs are parsed in a fresh context. The parsed module is discarded whether parsing succeeds or fails. `llvmFuzzerInitialize` is a no-op.

## Dependencies
It depends on MLIR builtin ops, diagnostics, context, parser APIs, and LLVM compiler attributes/StringRef.

## Integration points
This file connects fuzzing infrastructure to the MLIR parser with bytecode filtering so bytecode inputs are routed to bytecode parsing behavior rather than text parsing.

## Risks
The filter requires null termination and a magic prefix; interesting malformed inputs not satisfying that shape are ignored. The diagnostic handler drops diagnostics, which is appropriate for fuzzing but hides parse details during manual debugging.

## Test/build signals
The fuzzer should return `-1` for skipped inputs and `0` after parsing accepted bytecode-looking inputs without crashing.
