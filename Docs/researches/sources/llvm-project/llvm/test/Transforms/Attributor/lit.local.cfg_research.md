# Research: sources/llvm-project/llvm/test/Transforms/Attributor/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/Attributor/lit.local.cfg`
Purpose: local Attributor suite customization for FileCheck behavior. Important symbols/config: imports `ToolSubst`, defines `fc = ToolSubst("FileCheck", unresolved="fatal")`, then prepends a substitution mapping FileCheck to `FileCheck --allow-unused-prefixes`. Dependencies/integration: depends on lit’s `llvm.subst` layer; affects all tests under this subtree so they tolerate extra check prefixes. Risks/study notes: broad substitution can mask stale prefixes in tests, but intentionally relaxes maintenance burden for pass output variants.
