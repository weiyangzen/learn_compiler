# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrFMA3Info.cpp

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFMA3Info.cpp`
- Purpose: implements runtime lookup/classification for FMA3 opcode triplets, grouping 132/213/231 forms and distinguishing broadcast/rounding/masked variants.
- Important symbols/config: macro families (`FMA3GROUP_*`) build static sorted tables `Groups`, `BroadcastGroups`, and `RoundGroups`; `verifyTables()` checks sort order once with `std::atomic<bool>`.
- Dependencies: includes `X86InstrFMA3Info.h`, `X86InstrInfo.h`, and uses `X86II` TSFlag helpers like `getBaseOpcodeFor`, `EncodingMask`, `OpMapMask`, `EVEX_RC`, `EVEX_B`.
- Integration role: `getFMA3Group(unsigned Opcode, uint64_t TSFlags)` is the public query point for code that needs to reason about equivalent FMA3 forms without hardcoding every opcode.
- Risks: the lookup assumes the static tables stay sorted by the same form index used in `partition_point`; the FMA3 recognition filter is encoding/prefix-sensitive, so adding new encodings or prefixes would require table and predicate updates together.
- Study notes: understand the fast-path filter first (`BaseOpcode`, encoding, prefix), then the `FormIndex` computation, then why different tables are selected for EVEX broadcast vs EVEX rounding.
