# Research: sources/llvm-project/llvm/lib/Target/X86/X86ShuffleDecodeConstantPool.cpp

Source group: `group-006634-8dfdd28506f1`
Grouped report: `Docs/researches/groups/group-006634-8dfdd28506f1_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ShuffleDecodeConstantPool.cpp`
Purpose: decodes IR constant-pool vectors into shuffle masks for X86 shuffle/permute instructions when the mask is stored as a constant rather than an immediate.

Important symbols/configuration: `extractConstantMask` is the core utility. It accepts vector constants whose element type does not match the desired mask element width, repacks bits with `APInt`, tracks per-element undef via `UndefElts`, and returns raw mask elements. The decode entry points are:
- `DecodePSHUFBMask`: byte-wise decode; high bit means zero, low nibble selects within a 16-byte lane.
- `DecodeVPERMILPMask`: per-lane 32/64-bit element decode.
- `DecodeVPERMIL2PMask`: decodes selector bits, cross-source choice, and `M2Z` zeroing behavior.
- `DecodeVPPERMMask`: only accepts “plain source byte” and zero-fill forms; other VPPERM operations clear the mask to signal unsupported semantics.

Dependencies/integration: depends on `APInt`, LLVM IR `Constant`/`ConstantInt`/`UndefValue`, `FixedVectorType`, and sentinel values from `MCTargetDesc/X86ShuffleDecode.h`. These helpers are used by X86 shuffle analysis and matching code that wants semantic shuffle masks from constant-pool data.

Risks: failure is signaled implicitly by returning early or clearing `ShuffleMask`, so callers must treat an empty/unchanged mask as “decode failed.” `getZExtValue()` assumes decoded elements fit in 64 bits, which is consistent with the currently decoded mask element widths but is a hard boundary.

Study notes: the most useful thing to understand is lane locality. `DecodePSHUFBMask` and `DecodeVPERMIL*` do not decode absolute indices globally; they preserve instruction-specific lane semantics, which is exactly what later shuffle-combining code needs.
