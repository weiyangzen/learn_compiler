# Research: sources/rust/compiler/rustc_codegen_llvm/src/llvm/metadata_kind.rs

## Purpose

`metadata_kind.rs` defines Rust-side identifiers for LLVM's fixed metadata kind IDs. These constants let the backend attach and read well-known metadata such as TBAA, debug, range, type, KCFI, sanitizer, and aliasing metadata without doing string lookups for every use.

## Important APIs and Data Structures

- `MetadataKindId(c_uint)` is a transparent wrapper around LLVM metadata kind IDs.
- `declare_fixed_metadata_kinds!` generates constants in a private `fixed_kinds` module and re-exports them with `pub(crate) use`.
- Constants include `MD_dbg`, `MD_tbaa`, `MD_range`, `MD_alias_scope`, `MD_noalias`, `MD_type`, `MD_noundef`, `MD_annotation`, `MD_kcfi_type`, and other fixed LLVM metadata kinds.

## Control Flow

There is no runtime control flow. The macro expands a list of `FIXED_MD_KIND(name, value)` entries into `pub(crate) const` declarations. Consumers pass these IDs to LLVM metadata APIs.

## Dependencies

The file depends only on `libc::c_uint` and the corresponding LLVM/rustc wrapper expectations. The comment states that the values must remain synchronized with static assertions in `RustWrapper.cpp`.

## Integration Points

`llvm/mod.rs` re-exports this module. Type membership code uses `MD_type` and `MD_kcfi_type`; other backend components use the fixed IDs when attaching instruction, global, loop, sanitizer, and debug metadata through LLVM APIs.

## Risks

The risk is fixed-ID drift. If LLVM changes fixed metadata IDs or rustc updates LLVM without updating these constants and the C++ assertions, rustc can attach metadata under the wrong kind, causing silent misoptimization, lost debug/sanitizer information, or verifier failures.

## Test and Build Signals

Build-time C++ static assertions are the strongest signal. Codegen tests involving metadata-sensitive optimizations, debug info, KCFI, sanitizers, alias scopes, and range/noundef attributes should continue producing valid LLVM IR.
