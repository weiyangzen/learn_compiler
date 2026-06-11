# Research: sources/llvm-project/llvm/test/DebugInfo/X86/invalid-unit-header.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/invalid-unit-header.s`
Purpose: ensures units with incomplete mandatory split-unit headers are rejected rather than dumped. The `.debug_info.dwo` CU claims DWARFv5 split compile form but omits abbrev offset and DWO ID fields; the check asserts no `Compile Unit:` output appears. Dependency is strict unit-header parsing. Study note: this guards against lenient parsing that treats arbitrary payload bytes as later header fields.
