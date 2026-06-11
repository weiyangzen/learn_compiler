# Research: sources/llvm-project/llvm/test/MC/RISCV/function-call-invalid.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/function-call-invalid.s`
- Purpose: negative parser test for `call` operand syntax.
- Important symbols/config: only a bare symbol name is accepted; numeric immediates, relocation expressions, comma-separated extras, and arbitrary `@suffix`es are rejected, except deprecated/ignored `@plt`.
- Dependencies/integration: exercises pseudo-instruction parser rules rather than relocation emission.
- Risks/study notes: this sharply constrains surface syntax, preventing ambiguous reuse of `%hi/%lo/%pcrel_*` expression forms with the `call` pseudo.
