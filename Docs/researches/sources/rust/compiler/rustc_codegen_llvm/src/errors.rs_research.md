# Research: sources/rust/compiler/rustc_codegen_llvm/src/errors.rs

## Purpose

This file defines diagnostic types for the LLVM codegen backend. It covers duplicate symbols, target machine failures, LLVM pass/write errors, sanitizer and target-feature constraints, autodiff/offload configuration errors, LTO/bitcode issues, data-layout mismatches, compression warnings, and LLVM intrinsic validation errors.

## Important APIs/Data Structures

Most diagnostics are structs or enums deriving `Diagnostic`, such as `SymbolAlreadyDefined`, `SanitizerMemtagRequiresMte`, offload/autodiff errors, `LtoBitcodeFromRlib`, `WriteBytecode`, `CopyBitcode`, `UnsupportedCompression`, `MismatchedDataLayout`, and intrinsic errors.

`LlvmError` enumerates backend operation failures including output writing, target machine creation, LLVM pass execution, IR writing, ThinLTO preparation, bitcode loading, and bitcode parsing.

`ParseTargetMachineConfig` and `WithLlvmError` manually implement `Diagnostic` to adapt or enrich `LlvmError` messages.

## Control Flow

There is little runtime logic. Derived diagnostics specify message templates, notes, spans, and arguments. `ParseTargetMachineConfig::into_diag` converts an inner `LlvmError` into a formatted message and wraps it with a target-machine-config parse failure. `WithLlvmError::into_diag` matches the inner `LlvmError`, selects a message that includes the raw LLVM error string, delegates initial construction to `LlvmError::into_diag`, then replaces the primary message and adds the `llvm_err` argument.

## Dependencies

The file depends on `rustc_errors` diagnostic traits/types, `rustc_macros::Diagnostic`, `rustc_span::Span`, path and C string types, and small C string support for target triples.

## Integration Points

LLVM backend code imports these diagnostics when reporting user-facing or fatal backend conditions. Declaration code can report duplicate symbols, target-machine setup uses `ParseTargetMachineConfig`, LLVM pass/write call sites use `LlvmError` and `WithLlvmError`, and intrinsic lowering uses the intrinsic diagnostics.

## Risks

Message templates must keep arguments synchronized with struct fields and enum variants. Wrapping diagnostics must preserve useful context from LLVM without losing source spans where they exist. Configuration diagnostics should distinguish user-actionable setup errors from backend failures.

## Test/Build Signals

Signals include compile-fail tests matching diagnostic text, correct primary spans for symbol and intrinsic errors, LLVM failures including raw backend error details, and warning/fallback behavior for unsupported debuginfo compression.
