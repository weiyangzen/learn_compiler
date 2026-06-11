# Research: sources/llvm-project/llvm/test/MC/X86/apx/vmx-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/vmx-att.s`
- Purpose: AT&T-syntax APX coverage for VMX instructions `invept` and `invvpid`.
- Important symbols/config: tests one form using APX extended registers `%r28/%r29/%r19` without explicit `{evex}`, plus one `{evex}` form using legacy registers; rejects `i386` with `ERROR-COUNT-4`.
- Dependencies/integration: backend MC support for EVEX/APX register extension on VMX instructions and required xmmword memory operand size.
- Risks: these instructions are niche and may be under-tested elsewhere; high-register memory-index encoding is the main regression target.
- Study notes: `invept` and `invvpid` differ only in opcode byte `0xf0` vs `0xf1` in this test.
