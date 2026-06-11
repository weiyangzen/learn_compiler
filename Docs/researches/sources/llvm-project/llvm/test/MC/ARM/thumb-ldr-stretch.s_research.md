# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-ldr-stretch.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-ldr-stretch.s`
Layout/relaxation regression test ensuring growth of upstream branches does not spuriously widen later literal `ldr.n` instructions. The constructed function `fn` relies on `.p2align 2` to absorb stretch so three `ldr` literals remain narrow and a later `cbz` stays in range. This is a subtle assembler-layout integration test, not a simple encoding check.
