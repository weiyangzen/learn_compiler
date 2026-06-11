# Research: sources/llvm-project/llvm/test/MC/X86/LWP-64.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/LWP-64.s`
- Purpose: 64-bit LWP encoding coverage.
- Important configuration: `llvm-mc -triple x86_64-unknown-unknown --show-encoding`.
- Important symbols/patterns: tests both 32-bit and 64-bit destination forms such as `%r15d` vs `%r15`, and `%r13d` vs `%r13` for `llwpcb`/`slwpcb`; addressing modes cover absolute, base, base+index*4, negative disp8, and register-source forms.
- Dependencies: 64-bit MC encoding with REX-width distinctions.
- Integration role: ensures LWP instructions honor operand-width distinctions and 64-bit addressing/register encodings.
- Risks: width-sensitive opcodes are easy to regress because the distinction is carried in opcode/prefix bits rather than mnemonic spelling alone.
- Study notes: this is a good minimal example of LLVM testing one mnemonic across both logical operand sizes in x86-64 mode.
