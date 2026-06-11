# Research: sources/llvm-project/llvm/test/MC/AArch64/directive-arch_extension-negative.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/directive-arch_extension-negative.s`
Purpose: exhaustive negative testing for `.arch_extension no*` and dependency implications. It covers direct disables and implied disables/re-enables (`nofp`=>`nosimd`, `nolse`=>`nolse128`, `noras`=>`norasv2`, etc.); integration is extension dependency graph maintenance, and the study note is that this file is effectively a regression suite for feature implication rules.
