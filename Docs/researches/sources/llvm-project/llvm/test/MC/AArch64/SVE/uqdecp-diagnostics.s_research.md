# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecp-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecp-diagnostics.s`
Focused negative test for `uqdecp` predicate-width validation and MOVPRFX hazard reporting. The key symbol is predicate element suffix acceptance (`p?.h/s/d` but not `b/q` for the shown vector form); this integrates parser register-class checks with the generic MOVPRFX safety pass.
