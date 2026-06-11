# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/DWARF-LittleEndian.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/DWARF-LittleEndian.yaml`
Purpose: the little-endian counterpart to the previous file, using `LC_SEGMENT_64` and a slightly different DWARF section mix (`__compact_unwind`, `__eh_frame`). Important configuration is `IsLittleEndian: true`, 64-bit Mach-O header fields, and the same reconstructed `debug_str`/`debug_abbrev` content; integration role is cross-checking that structured DWARF dumping is endianness-independent. Risk/study note: compare this file against the big-endian variant to study which fields are endian-sensitive and which are semantic.
