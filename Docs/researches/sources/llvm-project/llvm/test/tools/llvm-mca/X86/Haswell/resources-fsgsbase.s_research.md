# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-fsgsbase.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-fsgsbase.s`
Purpose: validates instruction-table entries for `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` in 32-bit and 64-bit destination/source forms. Important symbols are the `HasSideEffects (U)` marks and the unusually high fixed latency `100`, with both `MayLoad` and `MayStore` flagged in the checks. Dependencies are the X86 FSGSBASE instruction definitions and Haswell-side modeling consumed by `llvm-mca`. Risks: these privileged/system-style instructions are modeled very abstractly, so the test mostly locks in a convention rather than observable microarchitectural truth. Study notes: all variants are treated identically in uOps, throughput, and port distribution, suggesting a coarse-grained scheduling model.
