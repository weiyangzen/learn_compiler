# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTX.td

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTX.td`
- Purpose: top-level TableGen description for the NVPTX target.
- Important symbols/config: includes target-independent `Target.td` plus NVPTX register/instruction definitions; models subtarget features as SM and PTX version features (`FeatureSM`, `FeaturePTX`), documents the SM ordering/encoding scheme in detail, defines 64-bit predicate `Is64Bit` and pointer register-class remapping, and declares `NVPTXInstrInfo`, `NVPTXAsmWriter`, and `NVPTX` target objects.
- Dependencies/integration: feeds all generated NVPTX `Gen*` includes referenced in build files and MC/codegen sources.
- Risks/study notes: the long comment on `FullSmVersion` encoding is important: many compatibility decisions can be derived from integer ordering rather than ad hoc tables.
