# Research: sources/llvm-project/llvm/unittests/DebugInfo/DWARF/DWARFDebugLineTest.cpp

Source group: `group-007237-4c3f167d4762`
Grouped report: `Docs/researches/groups/group-007237-4c3f167d4762_research.md`

## `sources/llvm-project/llvm/unittests/DebugInfo/DWARF/DWARFDebugLineTest.cpp`
- Purpose: exhaustive parser testbed for `.debug_line`, covering valid parsing, cache behavior, partial recovery, verbose dumping, section iteration, malformed prologues/opcodes, and address/line state machine edge cases.
- Important symbols: `CommonFixture` owns `Generator`, `DWARFContext`, `DWARFDataExtractor`, `DWARFDebugLine`, and separate recoverable/unrecoverable error callbacks; `checkDefaultPrologue` encodes the expected canonical prologue layout by DWARF version/format; `DebugLineParameterisedFixture` drives cross-product testing over versions and `DwarfFormat`; `AdjustAddressFixtureBase`, `OpIndexFixture`, and truncation fixtures target specific state-machine rules.
- Dependencies/configuration: uses `DwarfGenerator` line-table construction APIs (`addLineTable`, `addExtendedOpcode`, `setCustomPrologue`, `createBasicPrologue`), `DWARFDebugLine::SectionParser`, `DWARFContext`, and gtest error matchers. AIX disables some v5/debug_addr-sensitive tests.
- Integration role: this file is the main safety net for consumers of line tables. It validates not just success cases but LLVM’s split between recoverable warnings and fatal parse errors, cache invalidation via `clearLineTable`, parser `skip()` semantics, and string/path reconstruction for `getFileNameByIndex`.
- Risks/study notes: many checks rely on hardcoded byte offsets inside the synthetic line program, so generator layout changes can cascade into failures; the tests emphasize that malformed tables may still yield partial `LineTable` results; `maximum_operations_per_instruction`, `line_range`, and `minimum_instruction_length` directly affect address advancement and are a frequent source of “parsed but degraded” behavior.
