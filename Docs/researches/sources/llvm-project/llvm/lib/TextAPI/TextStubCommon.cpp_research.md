# Research: sources/llvm-project/llvm/lib/TextAPI/TextStubCommon.cpp

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/TextAPI/TextStubCommon.cpp`
- Purpose: shared YAML scalar/enum/bitset conversions used by Text Stub parsing and serialization.
- Important symbols: `ScalarTraits<FlowStringRef>`, `ScalarEnumerationTraits<ObjCConstraintType>`, `ScalarTraits<PlatformSet>`, `ScalarBitSetTraits<ArchitectureSet>`, `ScalarTraits<Architecture>`, `ScalarTraits<PackedVersion>`, `ScalarTraits<SwiftVersion>`, `ScalarTraits<UUID>`.
- Dependencies: `TextAPIContext` for file-version-sensitive parsing, `StringSwitch` for platform decoding, Mach-O enums and helper parsers such as `getArchitectureFromName()`.
- Integration role: centralizes YAML spelling differences and version quirks, especially `zippered` platform handling for TBD v3 and legacy Swift ABI spellings.
- Risks: `ScalarTraits<Architecture>::input()` always returns success even if `getArchitectureFromName()` yields an invalid/unknown architecture; `UUID` parsing/output is effectively a stub and intentionally non-semantic; platform parsing rejects `maccatalyst` except in v3, so schema/version mismatches fail here.
- Study notes: this file is mostly policy. If a YAML token is accepted or printed differently across formats, the rule usually lives here rather than in `TextStub.cpp`.
