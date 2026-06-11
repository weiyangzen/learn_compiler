# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependency-breaking-cmp.s

Source group: `group-007089-7b73f6ff8bcc`
Grouped report: `Docs/researches/groups/group-007089-7b73f6ff8bcc_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependency-breaking-cmp.s`
- Purpose: checks that `cmp %eax,%eax` is treated as dependency-breaking for flags production, so `cmovae` is not forced to wait on an incoming `%eax` value.
- Important configuration: `-timeline -timeline-max-iterations=3 -iterations=1500`; the header comment contrasts model behavior with a measured IPC note.
- Important symbols/data: just two instructions, `cmpl %eax,%eax` and `cmovael %ebx,%eax`. Expected throughput is `1.5` for the pair, with `cmovae` at `0.50` RThroughput.
- Dependencies/integration: validates flag-dependency analysis, conditional-move scheduling, and BdVer2 resource assignment (`PdEX0/PdEX1`) inside `llvm-mca`.
- Risks: dependency-breaking on flag-setting compares is subtle; a conservative model could incorrectly add a RAW dependence on `%eax` and reduce IPC. The test is intentionally tiny, so any regression shows up immediately in total cycles and timeline spacing.
- Study notes: the value of `%eax` is irrelevant to the flags outcome for `cmp reg,reg`; only the flags matter to `cmovae`. That is the entire optimization this test locks down.
