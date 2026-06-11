# Research: sources/llvm-project/llvm/test/TableGen/HwModeEncodeDecode.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/HwModeEncodeDecode.td`
Purpose: sanity test for coordinated hw-mode encode/decode generation. Important symbols are `ModeA`, `ModeB`, `fooTypeEncA/B`, plus `foo`, `bar`, `baz`; dependency is both emitter and disassembler generators. Integration role: checks separate decoder tables per mode and matching encoder bit tables/switches for instructions whose encodings vary by mode. Risk/study note: minimal baseline for later duplicate-suppression tests.
