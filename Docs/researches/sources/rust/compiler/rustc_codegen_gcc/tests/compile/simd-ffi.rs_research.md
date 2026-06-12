# Research: sources/rust/compiler/rustc_codegen_gcc/tests/compile/simd-ffi.rs

## Purpose

`simd-ffi.rs` is a rustc_codegen_gcc compile-only fixture focused on ABI checking for SIMD vector types passed across an FFI boundary. It is intended to prove the GCC backend accepts or rejects a narrow source construct with the same front-end behavior expected by rustc.

## Important APIs/Data Structures

The file defines repr SIMD/vector-like types and extern functions that exercise vector argument and return signatures. It is a compile fixture for backend ABI acceptance rather than a runtime comparison.

## Control Flow

The harness compiles the declarations and calls, forcing type layout, function signature creation, and any backend-specific SIMD ABI validation to run.

## Dependencies

The file depends on the Rust standard/core surface named in the snippet and on the `lang_tester` harness extracting the leading `// Compiler:` metadata. It has no local module dependencies beyond the declarations in the file.

## Integration Points

The fixture is discovered by the GCC backend compile-test runner under `tests/compile`. Its comments provide expected compiler status or stderr snippets, and the source exercises backend lowering without requiring a runtime execution step.

## Risks

SIMD FFI is target- and ABI-sensitive. The main risk is silently using a vector representation that GCC accepts but rustc's ABI model does not, or rejecting valid vector signatures on supported targets.

## Test/Build Signals

A useful signal is that the file is selected by the compile harness and that the emitted status/stderr matches the header. Regressions usually appear as unexpected successful compilation, missing diagnostics, or backend ICEs while lowering the construct.
