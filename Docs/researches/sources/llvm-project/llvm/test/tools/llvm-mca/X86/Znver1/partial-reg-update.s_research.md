# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update.s

Source group: `group-007155-f3eb58be88e6`
Grouped report: `Docs/researches/groups/group-007155-f3eb58be88e6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update.s`
- Purpose: base Zen 1 partial-register dependency test with byte/word/dword overlap.
- Configuration: `-iterations=1 -resource-pressure=false -timeline`.
- Sequence:
  - `imulw %ax, %cx`
  - `addb %al, %cl`
  - `addl %ecx, %ebx`
- Important checks:
  - All instructions are `1` uOp.
  - Total cycles `8` exceed simple latency sum because `addb %al, %cl` and then `addl %ecx, %ebx` serialize through `%cl/%ecx`.
  - Timeline wait times (`4.0`, `5.0`) show queueing from overlap hazards rather than port contention.
- Integration role: simplest mixed-width overlap case in the Znver1 suite.
- Risks: sensitive to byte-register dependency semantics, which are often special-cased in x86 models.
- Study notes: read this before the numbered variants; it establishes the general pattern.
