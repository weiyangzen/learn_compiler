# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update.s`
- Purpose: baseline partial-register update test for `imulw`, 8-bit `addb`, and a later 32-bit consumer.
- Important symbols/configuration: one straight-line region with `imul %ax,%cx`, `add %al,%cl`, `add %ecx,%ebx`; `-iterations=1`, `-timeline`.
- Dependencies: `llvm-mca` x86 subregister dependency tracking on Znver3 and `FileCheck`.
- Integration role: establishes that an 8-bit write to `%cl` keeps the subsequent `%ecx` consumer on the same dependency chain, matching x86 partial-register semantics.
- Risks: low-8 register behavior is a classic source of modeling bugs because it differs from 32-bit writes and interacts with prior 16-bit results.
- Study notes: this file is the compact reference case for the later `partial-reg-update-*` regressions; the later variants mostly elaborate this same dependency hazard with different producers or consumers.
