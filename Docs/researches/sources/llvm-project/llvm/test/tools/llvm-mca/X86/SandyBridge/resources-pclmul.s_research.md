# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-pclmul.s

Source group: `group-007132-ac200c07026a`
Grouped report: `Docs/researches/groups/group-007132-ac200c07026a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-pclmul.s`
- Purpose: same functional scope as `resources-clmul.s`: minimal Sandy Bridge regression for `pclmulqdq` register and memory-source forms.
- Important configuration: identical `RUN`, instruction expectations, and resource-pressure data to `resources-clmul.s`.
- Dependencies and integration: same dependencies as the earlier file: llvm-mca scheduling tables, X86 instruction parsing, and FileCheck.
- Risks: apparent duplicate of `resources-clmul.s`; unless there is an external grouping reason not visible here, this duplicates maintenance and can create redundant breakage.
- Study notes: if both files are intentional, they provide two manifest entries that should stay in lockstep; if they ever diverge, that itself is suspicious.
