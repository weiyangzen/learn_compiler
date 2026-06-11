# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-diagno-predicate.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-diagno-predicate.s`
- Purpose: negative test for feature-predicate diagnostics when required ISA extensions are disabled.
- Important symbols/configuration: `RUN` uses `not llvm-mc -triple arm64-linux-gnu -mattr=-fp-armv8,-crc`; sample instructions require `fp-armv8`, `neon`, `aes`, and `crc`.
- Dependencies/integration role: validates MC feature checking and user-facing error text for unavailable instructions.
- Risks: exact diagnostic wording is locked in; if feature naming changes, tests fail even if behavior is still correct.
- Study notes: concise reference for which LLVM feature bit guards `fcvt`, NEON `fmla`, `pmull`, and CRC instructions.
