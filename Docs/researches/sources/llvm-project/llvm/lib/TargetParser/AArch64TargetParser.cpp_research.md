# Research: sources/llvm-project/llvm/lib/TargetParser/AArch64TargetParser.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/AArch64TargetParser.cpp`
- Implements AArch64 CPU/arch/extension parsing, FMV priority/support mask construction, alias resolution, valid `-mcpu` list generation, and extension dependency enable/disable logic through `ExtensionSet`.
- Key dependencies are generated definition tables from `AArch64TargetParserDef.inc` plus ARM common canonicalization helpers; risks sit in the special-case dependency rules (`crypto`, `fp16`, SVE AES/SM4/SHA3 shorthands) where subtle architectural-version behavior is encoded procedurally rather than declaratively.
