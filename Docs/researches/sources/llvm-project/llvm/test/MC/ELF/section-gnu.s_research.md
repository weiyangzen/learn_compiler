# Research: sources/llvm-project/llvm/test/MC/ELF/section-gnu.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-gnu.s`
Tests GNU/Solaris retain-style section flags: `"R"` maps to `SHF_GNU_RETAIN` on GNU-ish OSABIs and `SHF_SUNW_NODISCARD` on Solaris, with correct ELF header OSABI. This couples section-flag semantics to target OS policy.
