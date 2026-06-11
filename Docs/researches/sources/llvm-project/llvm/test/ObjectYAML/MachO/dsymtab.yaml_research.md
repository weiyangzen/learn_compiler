# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/dsymtab.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/dsymtab.yaml`
Purpose: test dumping of Mach-O `LC_DYSYMTAB` indirect symbol data. Important configuration is the segment/section layout with GOT and lazy symbol pointer sections, but the checked output is only `LinkEditData.IndirectSymbols: [ 0x3, 0x4, 0x3 ]`; integration role is confirming the indirect symbol table is read from the linkedit region and surfaced structurally. Risk: reserved section indices and indirect-symbol ordering are the key ABI-sensitive parts.
