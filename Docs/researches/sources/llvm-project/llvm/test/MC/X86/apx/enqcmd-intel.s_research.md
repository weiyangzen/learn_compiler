# Research: sources/llvm-project/llvm/test/MC/X86/apx/enqcmd-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/enqcmd-intel.s`
- Purpose: Intel-syntax mirror for `enqcmd/enqcmds`, emphasizing `zmmword ptr` rendering and 32-bit vs 64-bit addressing forms.
- Important details: The encoded bytes match the AT&T file exactly while operand order becomes register first, memory second. This protects Intel parser/printer behavior for queue-command system instructions; study note is that explicit `zmmword ptr` is semantically important here.
