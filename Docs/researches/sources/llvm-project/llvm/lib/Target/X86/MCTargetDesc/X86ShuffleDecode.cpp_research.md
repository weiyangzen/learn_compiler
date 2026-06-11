# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ShuffleDecode.cpp

Source group: `group-006613-8a1dfdfa3855`
Grouped report: `Docs/researches/groups/group-006613-8a1dfdfa3855_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ShuffleDecode.cpp`
- Purpose: implements a large set of helpers that translate X86 shuffle/permute/broadcast instruction semantics into LLVM’s generic integer shuffle-mask form, using element indices plus `SM_SentinelUndef`/`SM_SentinelZero`.
- Important symbols: `DecodeINSERTPSMask`, `DecodePSHUF*`, `DecodeUNPCK*`, `DecodePSHUFBMask`, `DecodeVPERMIL*`, `DecodeVPERMV*`, `DecodeEXTRQIMask`, `DecodeINSERTQIMask`; most functions append to `SmallVectorImpl<int> &ShuffleMask` rather than returning a new mask.
- Dependencies/config: relies on `APInt`, `ArrayRef`, `SmallVectorImpl`, and `MathExtras::isPowerOf2_32`; lane behavior is hard-coded in multiple places (`128-bit` lanes for many AVX shuffles, `16` byte lanes for byte-granular ops, `NumElts/2` halves for others).
- Integration role: this is decode infrastructure for target-specific shuffle recognition/canonicalization elsewhere in X86 backend/MC layers; it turns immediates or raw build-vector masks into a uniform representation other passes can reason about.
- Risks/study notes: correctness is dominated by lane sizing, masked immediates, and source-numbering conventions (`NumElts + i` means second source); several functions silently return an empty mask on undecodable patterns (`DecodeVPPERMMask`, element-misaligned `EXTRQ/INSERTQ`), so callers must distinguish “not a pure shuffle” from “valid empty result”.
