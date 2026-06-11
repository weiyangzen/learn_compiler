# Research: sources/llvm-project/llvm/lib/Target/X86/X86InterleavedAccess.cpp

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InterleavedAccess.cpp`
- Purpose: implements X86-specific lowering for supported interleaved load/store groups by rewriting IR shuffles into AVX-friendly shuffle/load/store sequences.
- Important symbols/config: class `X86InterleavedAccessGroup` owns `Inst`, `Shuffles`, `Indices`, `Factor`, `Subtarget`, `DL`, `Builder`. Public API is `isSupported()` and `lowerIntoOptimizedSequence()`. Top-level entry points are `X86TargetLowering::lowerInterleavedLoad` and `lowerInterleavedStore`.
- Dependencies: uses `X86Subtarget` feature checks (`hasAVX()`), IR construction (`IRBuilder`, `CreateShuffleVector`, `CreateAlignedLoad/Store`, `CreateGEP`), `MVT` shuffle-mask helpers (`createUnpackShuffleMask`, `narrowShuffleMaskElts`), and vector utilities like `concatenateVectors`.
- Integration role: this is target-specific legalization/combining logic for interleaved accesses. It recognizes narrow cases only:
  - Factor 4: 4x64-bit load/store and 8-bit stores of certain wide sizes.
  - Factor 3: selected 8-bit load/store sizes.
  It decomposes vectors, transposes/deinterleaves with shuffle masks, then replaces original shuffles or emits new wide stores.
- Risks: support is intentionally narrow and encoded with hard size checks (`384/768/1536`, `256/512/1024/2048`, etc.), so behavior is brittle to type-shape changes. The shuffle-mask algorithms are correct-by-construction but dense; lane assumptions are hard-coded around 128-bit and 256-bit behavior. Pointer address space is rejected for loads, and GEP generation explicitly lacks `inbounds` handling.
- Study notes: the core flow is `isSupported` -> `decompose` -> one of `transpose_4x4` / `interleave8bitStride4*` / `interleave8bitStride3` / `deinterleave8bitStride3` -> replacement/store emission. If debugging a missed optimization, start at `isSupported()` and the exact vector bit-width checks.
