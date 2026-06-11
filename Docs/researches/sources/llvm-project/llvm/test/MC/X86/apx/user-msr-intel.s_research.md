# Research: sources/llvm-project/llvm/test/MC/X86/apx/user-msr-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/user-msr-intel.s`
- Purpose: Intel-syntax version of the APX user-MSR tests.
- Important symbols/config: mirrors the AT&T forms with Intel operand order, again exercising `r19` and `r23`.
- Dependencies/integration: validates Intel syntax handling for instructions with uncommon immediate/register semantics.
- Risks: operand-order confusion is plausible because read and write mnemonics flip intuitive source/destination roles.
- Study notes: the printed syntax makes the semantic asymmetry clearer: `urdmsr dst, imm` versus `uwrmsr imm, src`.
