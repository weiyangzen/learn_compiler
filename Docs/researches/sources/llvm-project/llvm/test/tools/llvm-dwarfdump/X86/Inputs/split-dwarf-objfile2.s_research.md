# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/split-dwarf-objfile2.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/split-dwarf-objfile2.s`
Second split-DWARF DWO object, analogous to objfile1 but centered on `main` calling both `_Z2f1v` and local `_ZL1xv`. Its debug info adds multiple `DW_TAG_GNU_call_site` entries and a declaration-only subprogram DIE for `f1`, exercising cross-object inline/call-site relationships. Integration is to pair with the shared skeleton input and enable multi-DWO scenarios. Study note: offsets and abstract-origin references differ materially from objfile1, so the pair should be read together.
