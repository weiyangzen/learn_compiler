# Research: sources/llvm-project/llvm/test/JitListener/lit.local.cfg

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/JitListener/lit.local.cfg`
Purpose: gates JitListener tests on Intel JIT events support and sets a compatibility environment variable. Important config requires `config.root.llvm_use_intel_jitevents` and exports `INTEL_JIT_BACKWARD_COMPATIBILITY=1`. Dependencies/integration: lit config plus process environment. Risks/study notes: environment mutation matters for reproducing listener behavior.
