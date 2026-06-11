# Research: sources/llvm-project/llvm/test/MC/X86/XSAVE-32.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/XSAVE-32.s`
- Purpose: i386 encoding checks for `xgetbv`, `xsetbv`, `xsave`, and `xrstor`.
- Important symbols/configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`; tests absolute, base-only, base+index, and signed displacement memory forms. `xgetbv`/`xsetbv` are registerless fixed opcodes.
- Integration role: validates MC-layer encoding of XSAVE instructions and 32-bit addressing forms.
- Risks/study notes: only positive encoding cases are covered; no invalid operand or feature-gating cases appear.
