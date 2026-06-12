# Research: sources/rustc_codegen_gcc/src/intrinsic/old_archs.rs

## Purpose

This file is a static legacy translation table from older LLVM architecture intrinsic names to GCC builtin names. The header comment says these translations used to be generated automatically, were stable, and were moved into this file to simplify the generator. It explicitly advises avoiding edits.

The file is not a lowering implementation by itself. It provides lookup data and an enum result type for callers that need to map an `(arch, intrinsic_name)` pair to a GCC builtin string.

## Important APIs and Data Structures

The file defines:

- `pub(crate) enum ArchCheckResult`
- `ArchCheckResult::Ok(&'static str)`: successful mapping to a GCC builtin name.
- `ArchCheckResult::UnknownIntrinsic`: the architecture is known, but the intrinsic name is not listed for it.
- `ArchCheckResult::UnknownArch`: the architecture key is not listed.
- `pub(crate) fn old_archs(arch: &str, name: &str) -> ArchCheckResult`: the lookup function.

The table is encoded as nested Rust `match` expressions. Supported architecture keys in this file are `AMDGPU`, `arm`, `cuda`, `hexagon`, `nvvm`, `ppc`, `ptx`, and `x86`.

The largest section is `x86`, covering many legacy names across addcarry/subborrow, AVX, AVX2, BMI, FMA, F16C, MMX, SSE, SSE2, SSE4.1, SSE4A, SSSE3, and XOP families. Smaller sections cover GPU, ARM, Hexagon, PowerPC/QPX, and PTX/NVVM-style builtins.

## Control Flow

`old_archs` immediately returns `ArchCheckResult::Ok(match arch { ... })`. The outer match selects an architecture. Each known architecture then has an inner `match name` table that returns a string literal GCC builtin name.

If the outer architecture is unknown, the function returns `ArchCheckResult::UnknownArch`. If the architecture is known but the intrinsic name is absent from that architecture's table, the inner match returns `ArchCheckResult::UnknownIntrinsic`.

There is no computation beyond lookup. There are no side effects, allocations, imports, feature gates, or runtime dependencies inside this file.

## Dependencies

The file has no explicit `use` dependencies. It depends only on Rust pattern matching and string slices.

Its practical dependency is its inclusion site. In `llvm.rs`, this file is included under `feature = "master"` with `include!("old_archs.rs")`, making `ArchCheckResult` and `old_archs` available in the `intrinsic::llvm` module. It is expected to cooperate with the newer generated `archs.rs` mapping included next to it.

The returned strings depend on GCC target builtin naming and availability. The table assumes the listed GCC names are recognized by the target backend when used.

## Integration Points

The integration point is the raw LLVM intrinsic resolver in `llvm.rs`. Unknown names from the explicit match in `llvm::intrinsic` are delegated to architecture mapping logic, and this legacy table supplies stable mappings for older architecture namespaces.

The enum is designed to let caller code distinguish three cases: successful mapping, known architecture with missing intrinsic, and entirely unknown architecture. That distinction is important for fallback ordering between old and newer generated architecture maps and for useful failure messages.

Because the file is included rather than imported as a normal module, its item visibility and names are scoped into the including module. Changes to item names or enum variants would break the include-site lookup code.

## Risks

The primary risk is staleness: the comment says the entries no longer changed, but GCC builtin availability and LLVM intrinsic naming can still vary by compiler version or target. A stale mapping may compile on one GCC/libgccjit version and fail on another.

The table is large and manually embedded, especially for `x86`. It is easy to introduce a typo in either LLVM intrinsic suffixes or GCC builtin names, and such errors may only surface in target-specific tests.

The function distinguishes `UnknownIntrinsic` from `UnknownArch`; callers must preserve that distinction. Treating both as the same failure could hide valid fallback opportunities or produce misleading diagnostics.

The file intentionally carries old architecture names and legacy mappings. Removing entries because they appear unused can break downstream code paths that still request older LLVM intrinsic names.

## Test and Build Signals

The minimum build signal is that `llvm.rs` compiles with `feature = "master"` when this file is included. Because there are no independent tests in the file, coverage should come from intrinsic resolution tests that call legacy names for each supported architecture and verify the mapped GCC builtin name.

Good lookup tests should cover one successful mapping and one unknown intrinsic per architecture, plus one unknown architecture. For integration, target-specific compile tests should exercise representative x86, AMDGPU/NVVM/PTX, ARM, Hexagon, and PowerPC mappings far enough to ensure the returned builtin names are accepted by libgccjit or produce the expected target-availability failure.
