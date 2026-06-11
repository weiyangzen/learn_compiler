# Research: sources/llvm-project/llvm/test/MC/X86/apx/vmx-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/vmx-intel.s`
- Purpose: Intel-syntax companion for APX VMX instruction coverage.
- Important symbols/config: same `invept`/`invvpid` forms, explicitly typed as `xmmword ptr`, with APX high-register addressing and `{evex}` legacy-register examples.
- Dependencies/integration: Intel parser/printer behavior for system instructions with memory-only structured operands.
- Risks: typed memory operand spelling is part of the contract here; wrong size text could hide parser ambiguity.
- Study notes: the non-`{evex}` forms show APX register extension can be implicit from operand choice.
