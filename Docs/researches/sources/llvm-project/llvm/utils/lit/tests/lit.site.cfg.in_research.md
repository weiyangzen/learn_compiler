# Research: sources/llvm-project/llvm/utils/lit/tests/lit.site.cfg.in

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/lit.site.cfg.in`
CMake/configure-time site config template. It fills in tool/source/build roots, initializes `lit.llvm`, and then delegates to the main `lit.cfg`. Integration role is build-tree execution of lit tests. Risk/study note: all `@VAR@` placeholders are generator-substituted, so this file is partly schema rather than executable source as checked into git.
