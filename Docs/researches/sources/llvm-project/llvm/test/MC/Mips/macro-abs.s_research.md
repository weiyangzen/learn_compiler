# Research: sources/llvm-project/llvm/test/MC/Mips/macro-abs.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-abs.s`
- Purpose/config/deps/integration: Verifies `abs` macro expansion under `llvm-mc -show-encoding` for same-register and different-register forms. It checks the canonical lowering to `bgez`, a delay-slot `nop` or `move`, then `neg`.
- Risks/study notes: The interesting dependency is operand aliasing: when dest==src the scheduler-visible sequence changes. Good starter file for understanding how MIPS macros exploit the branch delay slot.
