# Research: sources/llvm-project/llvm/test/MC/X86/apx/sub-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/sub-intel.s`
- Purpose: Intel-syntax mirror of the APX `sub` test matrix.
- Important symbols/config: same immediate/register/memory coverage as AT&T, with Intel destination-first printing and APX 3-operand forms like `sub r15, r9, 123`.
- Dependencies/integration: validates Intel parsing and text rendering for APX arithmetic extensions.
- Risks: APX 3-operand Intel syntax is particularly easy to misread; exact byte checks prevent silent operand-role swaps.
- Study notes: compare against `sub-att.s` when debugging whether a failure is in opcode selection or syntax lowering.
