# Research: sources/llvm-project/mlir/tools/mlir-parser-fuzzer/text/mlir-text-parser-fuzzer.cpp

## Purpose
This fuzzer entry point feeds null-terminated non-bytecode inputs into the MLIR text parser to find parser crashes.

## Important APIs/data structures
- `LLVMFuzzerTestOneInput` implements the libFuzzer callback.
- `MLIRContext` allows unregistered dialects, broadening accepted textual IR.
- A diagnostic handler suppresses diagnostic-driven exit behavior.
- `parseSourceString<ModuleOp>` attempts to parse the input as an MLIR module.

## Control flow
The callback rejects empty, one-byte, non-null-terminated, and bytecode-magic inputs. For accepted inputs, it constructs a fresh context, installs a diagnostic handler, parses the input, discards the result, and returns `0`. Initialization is a no-op.

## Dependencies
It depends on MLIR builtin ops, diagnostics, context, parser APIs, and LLVM support headers.

## Integration points
This is the text counterpart to the bytecode parser fuzzer and ensures bytecode-looking inputs are left for the bytecode fuzzer.

## Risks
The null-termination requirement filters the fuzzing corpus. Allowing unregistered dialects increases parser coverage but may skip diagnostics that would appear in stricter contexts.

## Test/build signals
Skipped inputs return `-1`; accepted text inputs return `0` unless the parser crashes or triggers sanitizer findings.
