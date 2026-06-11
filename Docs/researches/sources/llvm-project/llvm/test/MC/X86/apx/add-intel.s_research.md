# Research: sources/llvm-project/llvm/test/MC/X86/apx/add-intel.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/add-intel.s`
- Purpose: Intel-syntax mirror of the APX `add` suite, including `{nf}` forms.
- Important symbols/configuration: Intel operand order, explicit memory-size spellings, EVEX/no-flags decorators, and three-operand APX destinations.
- Integration role: locks syntax parity for APX `add` between Intel and ATT assembly parsers.
- Risks/study notes: like the ATT file, this is exhaustive on encoding shapes but not on runtime semantics.
