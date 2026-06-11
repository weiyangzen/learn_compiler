# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-x86_32.s

Source group: `group-007086-589ef5f18ed2`
Grouped report: `Docs/researches/groups/group-007086-589ef5f18ed2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-x86_32.s`
- Purpose: Atom instruction-table regression for uncommon legacy 32-bit-only x86 instructions such as `aaa`, `aad`, `aam`, `aas`, `bound`, `daa`, `das`, `into`, `leave`, and `salc`.
- Visible configuration: unlike the other files, the run line uses `-mtriple=i686-unknown-unknown`, so this file is explicitly mode-sensitive.
- Important symbols/data: many of these instructions have relatively high latency despite only `1` uop in the table; `bound`, `into`, and `salc` are flagged with `U`, and `leave` is the only checked `MayLoad` case here.
- Integration role: protects rare legacy entries in the Atom scheduling model that are easy to overlook because they are unavailable or irrelevant in normal 64-bit codegen.
- Risks/study notes: this is narrow by design; useful for ABI/toolchain completeness, but it does not cross-check 64-bit-mode exclusions or any exception semantics.
