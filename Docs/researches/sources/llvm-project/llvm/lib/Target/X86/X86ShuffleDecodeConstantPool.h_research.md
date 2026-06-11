# Research: sources/llvm-project/llvm/lib/Target/X86/X86ShuffleDecodeConstantPool.h

Source group: `group-006634-8dfdd28506f1`
Grouped report: `Docs/researches/groups/group-006634-8dfdd28506f1_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ShuffleDecodeConstantPool.h`
Purpose: local header declaring constant-pool shuffle decoding helpers for the X86 target.

Important symbols/configuration: declares `DecodePSHUFBMask`, `DecodeVPERMILPMask`, `DecodeVPERMIL2PMask`, and `DecodeVPPERMMask`, all writing decoded indices/sentinels into `SmallVectorImpl<int> &ShuffleMask`.

Dependencies/integration: only forward-declares `Constant` and `SmallVectorImpl`, keeping the interface lightweight. It pairs directly with `X86ShuffleDecodeConstantPool.cpp`.

Risks: the API contract is minimal; there is no explicit status return, so decode failure behavior is by convention through the output vector contents. Callers need to know that from the implementation.

Study notes: this header is effectively an internal utility surface for shuffle recognition from constant-pool masks, not a general-purpose IR shuffle API.
