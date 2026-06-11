# Research: sources/llvm-project/llvm/test/MC/MachO/gen-dwarf-macro-cpp.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/gen-dwarf-macro-cpp.s`
Purpose: regression for DWARF line info with macros in preprocessed assembly. The key goal is “don’t crash” and ensure `foo.S` appears in the line table after `.macro switcher` expansion. Risk: macro expansion and debug-location tracking interact in fragile ways.
