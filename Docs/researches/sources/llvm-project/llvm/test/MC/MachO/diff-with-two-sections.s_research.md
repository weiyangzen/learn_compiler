# Research: sources/llvm-project/llvm/test/MC/MachO/diff-with-two-sections.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/diff-with-two-sections.s`
Purpose: checks a section-difference expression across `__TEXT,__text` and `__TEXT,__eh_frame` can be resolved to zero here without relocations. `Ltmp4 = Leh_func_begin0-Ltmp3` is emitted into a coalesced `__eh_frame` section. Study note: this combines unusual section attributes with cross-section arithmetic.
