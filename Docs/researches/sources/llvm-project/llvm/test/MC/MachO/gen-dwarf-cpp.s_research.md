# Research: sources/llvm-project/llvm/test/MC/MachO/gen-dwarf-cpp.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/gen-dwarf-cpp.s`
Purpose: verifies DWARF line-table generation respects preprocessor line markers and include paths. `# 100 "t.s" 1` and `# 3 "inc/g.s"` should produce file table entries for `t.s` and `g.s` with `inc` as an include directory, and the first instruction line maps to 102. Integration role: debug-info source mapping correctness for preprocessed assembly.
