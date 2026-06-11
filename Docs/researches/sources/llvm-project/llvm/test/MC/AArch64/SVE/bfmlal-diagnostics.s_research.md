# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmlal-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmlal-diagnostics.s`
Negative BF16 test for `bfmlalb/bfmlalt`, pinning indexed lane range `[0,7]`, restricted indexed source bank `z0.h..z7.h`, valid vector kind suffixes, width matching, and predicated movprfx unpredictability. The caret-based `FileCheck` output makes this one especially useful for studying exact parser diagnostics.
