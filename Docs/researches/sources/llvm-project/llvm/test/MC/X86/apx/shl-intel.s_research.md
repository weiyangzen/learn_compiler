# Research: sources/llvm-project/llvm/test/MC/X86/apx/shl-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shl-intel.s`
- Purpose: Intel-syntax matrix for APX `shl`.
- Important symbols/config: mirrors AT&T coverage for immediates, `cl`, implicit 1, memory/reg destinations, `{evex}`, `{nf}`, and 3-operand APX forms.
- Dependencies/integration: exercises Intel operand order and pretty-printing alongside identical opcode coverage.
- Risks: because Intel syntax places destination first, APX 3-operand printing is easy to mishandle even if AT&T is correct.
- Study notes: useful to verify that destructive 2-op and non-destructive 3-op forms remain distinguishable in Intel syntax.
