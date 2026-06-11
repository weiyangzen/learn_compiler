# Research: sources/llvm-project/llvm/test/tools/llvm-profgen/Inputs/split-dwarf-single.o.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-profgen/Inputs/split-dwarf-single.o.yaml`
ELF relocatable object fixture for split DWARF “single” mode. Key pieces are paired `.debug_*` and `.debug_* .dwo` sections, `SHF_EXCLUDE` flags, a small `debug_addr` table, and the embedded build instructions documenting how the object was produced. Integration role is validating `llvm-profgen` handling of profiling-oriented split DWARF metadata from a single object; risk is that raw hex-encoded DWARF is hard to maintain manually.
