# Research: sources/llvm-project/llvm/test/MC/X86/apx/dec-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/dec-intel.s`
- Purpose: Intel-syntax companion for APX `dec`, validating both unary and explicit destination forms with `{nf}`.
- Important details: It confirms Intel rendering like `dec bl, bl` or `dec r9, qword ptr [...]`, which differs materially from legacy Intel `dec` expectations. This protects Intel syntax support for APX unary extensions; study note is that the explicit two-operand form is the unusual part to watch.
