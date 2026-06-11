# Research: sources/llvm-project/llvm/test/MC/X86/apx/adc-intel.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/adc-intel.s`
- Purpose: Intel-syntax mirror of the APX `adc` coverage.
- Important symbols/configuration: same EVEX and three-operand forms, with Intel operand order and explicit memory-size keywords.
- Integration role: syntax-parity coverage for the APX `adc` frontend.
- Risks/study notes: largely duplicates ATT coverage by design; still valuable because syntax bugs often diverge.
