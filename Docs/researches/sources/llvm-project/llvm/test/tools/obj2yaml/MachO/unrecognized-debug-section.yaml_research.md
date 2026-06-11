# Research: sources/llvm-project/llvm/test/tools/obj2yaml/MachO/unrecognized-debug-section.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/MachO/unrecognized-debug-section.yaml`
Purpose: ensures unrecognized Mach-O debug sections like `__debug_foo` are dumped as raw section `content`, not misparsed as DWARF. Important config: standard `LC_SEGMENT_64` + `__DWARF` segment metadata with 5-byte payload. Integration role: negative coverage for DWARF section-name dispatch. Risk/study note: protects against over-eager parser expansion when new `__debug_*` names appear.
