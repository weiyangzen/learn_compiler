# Research: sources/llvm-project/llvm/test/MC/X86/lit.local.cfg

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/lit.local.cfg`
Purpose: per-directory test gating so X86 MC tests are skipped when the build lacks X86 support. Important symbol is `config.root.targets`; it sets `config.unsupported = True` if `"X86"` is absent. Integration role: keeps the suite target-aware; risk is silent false failures on non-X86 builds.
