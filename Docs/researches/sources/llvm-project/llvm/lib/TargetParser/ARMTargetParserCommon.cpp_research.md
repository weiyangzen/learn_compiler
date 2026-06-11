# Research: sources/llvm-project/llvm/lib/TargetParser/ARMTargetParserCommon.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/ARMTargetParserCommon.cpp`
- Holds ARM/AArch64 shared canonicalization and parsing helpers: arch synonyms, canonical arch-name stripping, ISA/endian parsing, and branch-protection spec parsing.
- It integrates beneath both ARM and AArch64 parsers; study note: `parseBranchProtection` encodes a small ad hoc grammar (`standard`, `none`, `bti`, `pac-ret`, `gcs`) and returns the first bad token via `Err`, which is useful for diagnostics but easy to desynchronize if option syntax changes.
