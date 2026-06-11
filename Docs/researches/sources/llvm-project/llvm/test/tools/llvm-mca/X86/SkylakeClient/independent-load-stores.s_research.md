# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/independent-load-stores.s

Source group: `group-007144-2921b0f53192`
Grouped report: `Docs/researches/groups/group-007144-2921b0f53192_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/independent-load-stores.s`
- Purpose: checks alias-analysis impact on repeated memory RMW instructions by comparing default no-alias behavior with `-noalias=false`.
- Important configuration: two RUN lines on Skylake with `-timeline -timeline-max-iterations=1`; one uses default no-alias assumptions, the other forces aliasing. Check prefixes split common, `NOALIAS`, and `YESALIAS` expectations.
- Important symbols/content: ten `addq $44, offset(%r14)` instructions at distinct offsets. Summary, timeline, and average-wait data are compared across the two alias modes.
- Dependencies/integration: depends on `llvm-mca` memory-dependence/alias heuristic rather than instruction semantics. Resource tables are identical; only scheduling behavior and total cycles change sharply.
- Risks: easy to misread as a core scheduling test when it is really a memory-disambiguation test. Any change in default alias policy, queue modeling, or timeline formatting will perturb large parts of the file.
- Study notes: the key result is methodological: same code, same per-instruction tables, radically different total cycles when all stores are conservatively serialized. This file is a compact demonstration of the practical effect of alias analysis inside `llvm-mca`.
