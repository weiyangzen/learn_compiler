# Research: sources/rust/compiler/rustc_codegen_llvm/src/llvm/diagnostic.rs

## Purpose

This file wraps raw LLVM diagnostic records into Rust-side diagnostic structures used by the LLVM backend. It decodes optimization remarks, source-manager diagnostics, inline assembly diagnostics, PGO diagnostics, linker diagnostics, unsupported-feature diagnostics, and unknown LLVM diagnostic kinds.

The primary goal is to turn opaque LLVM `DiagnosticInfo` and `SMDiagnostic` pointers into structured Rust values with messages, source snippets, spans, levels, and classification.

## Important APIs and Data Structures

- `OptimizationDiagnosticKind` classifies optimization diagnostics into remark, missed, analysis, FP commute analysis, aliasing analysis, failure, and other remark classes.
- `OptimizationDiagnostic<'ll>` contains the optimization diagnostic kind, pass name, LLVM function, source location, filename, and message.
- `OptimizationDiagnostic::unpack` calls `LLVMRustUnpackOptimizationDiagnostic` through nested `build_string` buffers and fills default filename text when LLVM provides none.
- `SrcMgrDiagnostic` stores source-manager diagnostic level, message, and optional source buffer plus `InnerSpan` ranges.
- `SrcMgrDiagnostic::unpack` calls `LLVMRustUnpackSMDiagnostic`, recovers post-substitution inline assembly text, and constructs primary and range spans.
- `InlineAsmDiagnostic` stores inline assembly level, cookie, message, and optional source data.
- `InlineAsmDiagnostic::unpackInlineAsm` handles LLVM inline-asm diagnostics without source-manager data.
- `InlineAsmDiagnostic::unpackSrcMgr` handles source-manager diagnostics and preserves the LLVM cookie.
- `Diagnostic<'ll>` is the top-level enum returned by `Diagnostic::unpack`.

## Control Flow

`Diagnostic::unpack` asks LLVM for the diagnostic kind using `LLVMRustGetDiagInfoKind`, then matches the kind:

- Inline asm diagnostics are unpacked as `InlineAsmDiagnostic`.
- Optimization remark variants are unpacked as `OptimizationDiagnostic` with the corresponding local kind.
- PGO, linker, and unsupported diagnostics keep the raw `DiagnosticInfo` reference for later handling.
- Source-manager diagnostics are converted into inline-assembly diagnostics with recovered source/ranges.
- Unrecognized kinds become `UnknownDiagnostic`.

The source-manager path initializes fixed storage for up to eight range endpoints, lets LLVM fill the active count, and then maps them into `rustc_span::InnerSpan` values.

## Dependencies

This file depends on:

- `libc::c_uint` for LLVM line/column/range fields.
- `rustc_span::InnerSpan` for source-range reporting.
- Local LLVM FFI types and helpers from the parent `llvm` module: `DiagnosticInfo`, `SMDiagnostic`, `DiagnosticKind`, `DiagnosticLevel`, `Value`, `build_string`, `twine_to_string`, and unpacking functions.

## Integration Points

- Backend diagnostic handlers can call `Diagnostic::unpack` when LLVM invokes diagnostic callbacks.
- Inline assembly reporting integrates with rustc source spans through the `cookie` field and optional recovered source text.
- Optimization remarks integrate with pass names, function values, file/line/column, and messages that can be forwarded into rustc diagnostics or optimization-reporting machinery.
- PGO, linker, and unsupported diagnostics are classified here but intentionally preserve raw LLVM diagnostic references for specialized handling elsewhere.

## Risks

- All unpacking functions are unsafe FFI boundaries. They assume LLVM returns valid pointers, UTF-8-compatible strings where expected, and range counts within the provided buffer protocol.
- `OptimizationDiagnostic::unpack` unwraps the function pointer and expects valid UTF-8 pass names/messages. Invalid data from LLVM will panic.
- Source range capacity is fixed to eight endpoints/four ranges plus the primary location convention used here. If LLVM provides more ranges, behavior depends on the wrapper's truncation/count semantics.
- The method name `unpackInlineAsm` is non-snake-case but local; changing it is low risk except for churn.
- Unknown diagnostic kinds are preserved but not interpreted, so new LLVM diagnostics may be silently less informative until the match is updated.

## Test and Build Signals

- Inline assembly tests should verify diagnostics with and without source-manager records, including recovered substituted assembly and span ranges.
- Optimization remark tests should verify pass name, location, filename fallback, and message decoding.
- LLVM diagnostic callback smoke tests are useful for PGO, linker, unsupported, and unknown diagnostic classifications.
- FFI string handling should be covered indirectly by diagnostics containing nontrivial text.
- This research pass did not run tests; it inspected only the listed source file.
