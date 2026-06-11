# Research: sources/llvm-project/llvm/test/MC/X86/LWP-32.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/LWP-32.s`
- Purpose: 32-bit encoding regression test for AMD LWP instructions.
- Important configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`.
- Important symbols/patterns: covers `llwpcb`, `slwpcb`, `lwpins`, and `lwpval`; `lwpins`/`lwpval` include immediate `$0`, memory/register source variations, and a `%edx` destination.
- Dependencies: X86 MC support for the LWP extension and FileCheck.
- Integration role: protects rarely used opcode encodings that may not get coverage from mainstream tests or application code.
- Risks: niche ISA support is prone to accidental breakage or removal during cleanup because few other tests exercise it.
- Study notes: the emitted encodings show these instructions use unusual multi-byte opcode sequences plus trailing immediate fields, making them helpful examples of nonstandard X86 forms.
