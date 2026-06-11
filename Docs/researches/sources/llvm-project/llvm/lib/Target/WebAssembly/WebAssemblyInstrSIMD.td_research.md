# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrSIMD.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrSIMD.td`
This is the large SIMD instruction/pattern corpus. It introduces SIMD-specific instruction templates (`SIMD_I`, `RELAXED_I`, `HALF_PRECISION_I`), vector metadata records (`I8x16`, `I16x8`, `F32x4`, etc.), then covers vector loads/stores, splats, lane ops, shuffles/swizzles, arithmetic, comparisons, reductions, conversions, narrowing/extending, FP16, relaxed SIMD, and dot-product style operations. Integration is extensive: it reuses scalar memory `LoadPat`/`StorePat`, scalar conversion idioms, many wasm-specific custom SDNodes, and feature predicates such as `HasSIMD128`, `HasRelaxedSIMD`, and `HasFP16`. Main risks/study notes: this file encodes a lot of backend intelligence via rewrite patterns, some half-precision paths still rely on intrinsics because LLVM IR half support is awkward, and opcode numbering/predicate layering is dense enough that debugging usually requires tracking both the multiclass expansion and the specific `Pat` that fired.
