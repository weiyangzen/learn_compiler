# Research: sources/llvm-project/polly/include/polly/CodeGen/RuntimeDebugBuilder.h

## Purpose
Declares helpers for injecting runtime debug printing into generated LLVM IR.

## Important APIs/data structures
Defines `RuntimeDebugBuilder` with static `getPrintableString`, `isPrintable`, and variadic `createCPUPrinter`. Private overloads collect `llvm::Value *`, `StringRef`, and `ArrayRef<Value *>`, then emit printf/vprintf/fflush calls. Declares global flags `PollyDebugPrinting` and `TraceStmts`.

## Control flow
Template overloads accumulate printable arguments into a vector, convert strings into globals, and delegate to non-template printer creation. CPU printing emits libc calls with a generated format string and values.

## Dependencies
Depends on Polly `IRBuilder`, LLVM `ArrayRef`, `StringRef`, `Value`, `Function`, and the target module's libc `printf`/`vprintf`/`fflush` declarations.

## Integration points
Used by code generation tracing and debugging paths, including statement tracing from block generation.

## Risks
Only printable LLVM types are supported. Injected calls affect generated code behavior and optimization. Format-string construction must match value types.

## Test/build signals
Validated by compilation of tracing paths and tests that enable debug/statement printing and inspect emitted calls or runtime output.
