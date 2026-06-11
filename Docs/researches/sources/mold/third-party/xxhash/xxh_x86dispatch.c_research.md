# Research: sources/mold/third-party/xxhash/xxh_x86dispatch.c

Source group: `group-007426-fc6d15f0bac5`
Grouped report: `Docs/researches/groups/group-007426-fc6d15f0bac5_research.md`

## `sources/mold/third-party/xxhash/xxh_x86dispatch.c`
Purpose: x86/x86_64 runtime dispatcher for XXH3 long-input vectorized implementations, selecting scalar/SSE2/AVX2/AVX512 code paths at startup or lazily.

Important symbols/configuration:
- Hard-gated to x86 via preprocessor error.
- Feature toggles `XXH_DISPATCH_SCALAR`, `XXH_DISPATCH_AVX2`, and `XXH_DISPATCH_AVX512` auto-detect compiler support and can be overridden.
- `XXH_TARGET_SSE2`, `XXH_TARGET_AVX2`, `XXH_TARGET_AVX512` use per-function target attributes on GCC/clang-cl; MSVC falls back to plain declarations.
- `XXH_cpuid()` and `XXH_xgetbv()` are the hardware/OS capability probes.
- `XXH_featureTest()` returns a `XXH_VECTOR` enum value after checking CPUID leaves, SSE2, OSXSAVE, AVX2, and AVX512F support.
- `XXH_DEFINE_DISPATCH_FUNCS` macro generates per-ISA wrappers for long-hash/update internals.
- `XXH_kDispatch` / `XXH_kDispatch128` are static tables of selected function pointers; `XXH_g_dispatch` / `XXH_g_dispatch128` are the active tables.
- `XXH_setDispatch()` is marked constructor when supported, otherwise lazy initialization is done in public entrypoints.

Dependencies:
- Includes SIMD intrinsics headers conditionally.
- Defines `XXH_INLINE_ALL` and `XXH_X86DISPATCH` before including `xxhash.h`, so it depends on internal XXH3 helpers such as `XXH3_hashLong_*_internal`, `XXH3_accumulate_*`, `XXH3_scrambleAcc_*`, `XXH3_initCustomSecret_*`, `XXH3_kSecret`, and vector enum constants.

Integration role:
- Provides alternate exported APIs like `XXH3_64bits_dispatch()` and `XXH3_128bits_dispatch()` that preserve a generic binary while still using the best supported SIMD path at runtime.
- The corresponding header can macro-replace normal XXH3 names, making dispatch transparent to callers.

Risks:
- Build flags matter: file comments explicitly warn not to compile with globally enabled AVX/AVX2/AVX512, or the binary loses compatibility with older CPUs.
- Constructor availability affects initialization model; if constructors are unsupported, first-call lazy setup depends on null checks in wrappers.
- Uses inline assembly for CPUID/XGETBV and PIC-specific EBX preservation on 32-bit x86; this is performance-oriented but architecture/compiler-fragile code.
- Dispatch tables assume enum ordering matches table indices; assertions guard this, but it is a hard coupling to `xxhash.h`.

Study notes:
- Dispatch only affects long-path XXH3/XXH128 and update functions visible here; short-input logic still routes through generic `XXH3_*_internal`.
- The file is effectively an optional binary-distribution feature: one artifact, multiple ISA-specialized implementations.
