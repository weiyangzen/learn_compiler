# Research: sources/llvm-project/llvm/test/MC/X86/apx/user-msr-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/user-msr-att.s`
- Purpose: AT&T-syntax test for APX user-mode MSR instructions `urdmsr` and `uwrmsr`.
- Important symbols/config: checks immediate-MSR-index forms and register-register forms, including extended APX registers `%r19`/`%r23`; rejects `i386` with `ERROR-COUNT-8`.
- Dependencies/integration: `llvm-mc --show-encoding`; this is specialized opcode coverage for new APX system-style instructions.
- Risks: extended-register numbering beyond legacy GPRs is a key fragility; immediate form encodes a 32-bit literal and could regress in width or operand order.
- Study notes: `urdmsr` and `uwrmsr` share opcode `0xf8` but differ in EVEX prefix contents (`...7f...` vs `...7e...`).
