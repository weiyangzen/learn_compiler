# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/unittests/Core/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/unittests/Core/BUILD.gn`
Builds `CoreTests` against BOLT core, profile, rewrite, MC/object support, and target registries. Conditional `AARCH64_AVAILABLE`/`X86_AVAILABLE` plus private LLVM include paths mirror production target layering. Risk is tests inheriting fragile private-header dependencies from the target backends.
