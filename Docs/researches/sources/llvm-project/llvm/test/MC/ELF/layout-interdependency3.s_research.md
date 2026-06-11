# Research: sources/llvm-project/llvm/test/MC/ELF/layout-interdependency3.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/layout-interdependency3.s`
Similar convergence coverage using `.space` instead of `.zero`, with two interdependent sections `.p` and `.q`. It checks both final instruction placement and the absence of prior negative-size failures.
