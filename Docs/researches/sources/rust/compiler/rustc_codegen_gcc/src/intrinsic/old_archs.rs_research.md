# Research: sources/rust/compiler/rustc_codegen_gcc/src/intrinsic/old_archs.rs

## Purpose
`old_archs.rs` is a legacy static translation table for architecture-specific LLVM intrinsic suffixes that no longer change often. It maps an architecture string plus an intrinsic name fragment to a GCC builtin symbol and reports whether an architecture or intrinsic was unknown. The file is included from `llvm.rs` under `feature = "master"`.

## Important APIs/Data Structures
- `ArchCheckResult` is the lookup result enum:
  - `Ok(&'static str)` carries the GCC builtin name.
  - `UnknownIntrinsic` means the architecture was recognized but the intrinsic name was not in that architecture's table.
  - `UnknownArch` means the architecture key itself was not represented.
- `old_archs(arch, name)` is the only lookup function. It returns `ArchCheckResult::Ok(...)` around a nested `match` result or exits early with one of the unknown variants.
- Supported architecture keys in this file are `AMDGPU`, `arm`, `cuda`, `hexagon`, `nvvm`, `ppc`, `ptx`, and `x86`.

## Control Flow
Callers pass a parsed architecture name and a remaining intrinsic name. `old_archs()` first matches the architecture. For a known architecture, it enters that architecture's intrinsic-name match and returns the corresponding GCC builtin symbol. If the name is not present in a known architecture table, the function returns `UnknownIntrinsic`. If the outer architecture match has no entry, it returns `UnknownArch`.

The x86 arm is by far the largest table. It covers historical x86 LLVM intrinsic names for addcarry/subborrow, AVX and AVX2 operations, AVX-512 masks, gathers, scatters, FMA forms, MMX/SSE/SSE2/SSE4/XOP operations, rdtscp, and related vector operations. Smaller tables cover AMDGPU arithmetic helpers, ARM coprocessor/thread-pointer operations, CUDA/NVVM/PTX synchronization and device-register helpers, Hexagon builtins, and PPC QPX operations.

## Dependencies
- This file has no imports and depends only on Rust pattern matching and string literals.
- It is consumed through `include!("old_archs.rs")` in `llvm.rs` when `feature = "master"` is enabled.
- It depends conceptually on the parser or mapper in the included architecture intrinsic machinery to split a full LLVM intrinsic name into the `arch` and `name` arguments.
- The GCC builtin names must exist for the selected target and libgccjit/GCC version; the table does not validate availability.

## Integration Points
- `llvm.rs` falls back from its explicit intrinsic map to generated architecture mapping, which can call this legacy table for older architecture groups.
- The result categories let the higher-level mapper distinguish "try another table or report unsupported architecture" from "known architecture but missing intrinsic".
- Because the file is included into the `llvm.rs` module, `ArchCheckResult` and `old_archs()` live in the same module namespace as the rest of the LLVM intrinsic mapping code.

## Risks
- The file header says to avoid editing it; manual edits can desynchronize legacy generated mappings from expected LLVM/GCC names.
- There is no type or signature metadata. A correct string lookup can still produce an unusable builtin if GCC expects different operands or the caller lacks a needed adjustment shim.
- Architecture name casing is exact, as seen with `AMDGPU` versus lowercase keys like `arm`, `nvvm`, `ptx`, and `x86`.
- `UnknownIntrinsic` versus `UnknownArch` behavior is part of the fallback contract; collapsing those cases would make diagnostics and fallback selection less precise.
- Large static x86 matches are easy to duplicate, omit, or mis-sort, and errors are hard to detect without targeted intrinsic coverage.

## Test/Build Signals
- Build with `feature = "master"` to ensure the include path and enum/function names remain compatible with `llvm.rs`.
- Unit-style lookup checks should cover at least one known intrinsic and one unknown intrinsic for each architecture key, plus an unknown architecture.
- Codegen tests should exercise representative legacy mappings from small tables and from the large x86 table, especially entries that require argument or return adjustment elsewhere.
- Target matrix builds are useful because a lookup can succeed even when the GCC target builtin is unavailable for the active backend target.
- Since this is intended as a stable generated-era table, diffs to this file should trigger review against the original generator or upstream intrinsic naming data.
