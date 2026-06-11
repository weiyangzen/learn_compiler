# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-xsave.s

Source group: `group-007115-537eedb7bb65`
Grouped report: `Docs/researches/groups/group-007115-537eedb7bb65_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-xsave.s`

Purpose: focused Haswell test for XSAVE-family state-management instructions and `xgetbv/xsetbv`.

Important symbols/configuration: `RUN:` is the standard Haswell `-instruction-tables` invocation. Covered mnemonics are `xgetbv`, `xrstor`, `xrstors`, `xsave`, and `xsetbv`, with checks for uOps/latency/resource pressure and side-effect tagging.

Dependencies/integration role: verifies modeling of privileged or extended-state instructions separately from the much larger general x86-64 file, keeping XSAVE-state behavior easy to diff.

Risks/study notes: these instructions are memory- and state-heavy, so their metrics are coarse and model-dependent. `xrstor` and `xrstors` are intentionally identical here; if LLVM ever differentiates them, this file will catch it immediately.
