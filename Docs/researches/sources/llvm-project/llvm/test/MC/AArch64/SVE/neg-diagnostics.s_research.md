# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/neg-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/neg-diagnostics.s`
Purpose: negative tests for predicated unary `neg`. It checks destination/source element-size matching, required predicate suffix (`/m`), and restricted predicate range. Risk: this file distinguishes parser errors for missing `/m` from semantic predicate-range failures.
