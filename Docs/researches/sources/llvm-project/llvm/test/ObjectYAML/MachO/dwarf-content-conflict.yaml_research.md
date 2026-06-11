# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/dwarf-content-conflict.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/dwarf-content-conflict.yaml`
Purpose: negative test that forbids specifying the same DWARF section both structurally under `DWARF` and as raw section `content`. Important symbols are `__debug_str`, `content: 1234`, and the conflicting `DWARF.debug_str` string list; integration role is input validation before object emission. Risk/study note: this documents a strict single-source-of-truth rule for DWARF-backed sections.
