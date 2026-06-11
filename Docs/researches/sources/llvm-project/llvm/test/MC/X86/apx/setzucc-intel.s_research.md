# Research: sources/llvm-project/llvm/test/MC/X86/apx/setzucc-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/setzucc-intel.s`
- Purpose: Intel-syntax coverage for `setzucc` and its aliases.
- Important symbols/config: mirrors the AT&T matrix for `al` and `byte ptr [rax]`, then rechecks alias normalization to canonical `setzu*` spellings.
- Dependencies/integration: Intel parser and printer only; no architecture-rejection test in this file.
- Risks: same alias-printing risk as AT&T version, plus Intel memory spelling stability.
- Study notes: this file is primarily about front-end syntax parity, not new opcode space.
