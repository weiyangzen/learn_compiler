# Research: sources/rustc_codegen_gcc/tools/generate_intrinsics.py

## Purpose

This maintenance script generates GCC intrinsic mappings from LLVM TableGen JSON data.

## Important APIs and Data Structures

Important APIs are `run_command`, `clone_repository`, `extract_intrinsics_from_llvm`, `update_intrinsics`, `llvm-tblgen --dump-json`, sparse checkout of `llvm-project`, and writing `src/intrinsic/archs.rs`.

## Control Flow

It ensures an LLVM checkout exists, extracts target-prefixed intrinsics with `ClangBuiltinName`, groups and sorts them by architecture, writes a Rust matcher that strips the `llvm.` prefix and falls back to old mappings, then runs `rustfmt`.

## Dependencies

It depends on Python, git, LLVM source files, `llvm-tblgen`, JSON output format, rustfmt, and the backend's generated `archs.rs` contract.

## Integration Points

It integrates with SIMD/arch intrinsic lowering and with `check_intrinsics_duplicates.py` to keep generated and manual mappings from overlapping.

## Risks

Risks include interactive update prompts blocking automation, LLVM JSON schema changes, invalid conversions for `_round_mask` builtins, and overwriting generated Rust with stale mappings.

## Test and Build Signals

The signal is a regenerated `src/intrinsic/archs.rs` that formats successfully and passes duplicate checks.
