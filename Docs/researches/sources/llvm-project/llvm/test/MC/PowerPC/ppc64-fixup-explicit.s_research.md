# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-fixup-explicit.s

Source group: `group-006932-5ac362b61d6b`
Grouped report: `Docs/researches/groups/group-006932-5ac362b61d6b_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-fixup-explicit.s`
- Purpose: checks that GOT-based references always produce explicit relocations, even when the referenced symbol is local.
- Important symbols/config: local label `target:`, modifiers `@got`, `@got@ha`, `@got@l`, `@got@h`, DS-form loads, and relocation checks using `llvm-readobj -r` for `R_PPC64_GOT16`, `R_PPC64_GOT16_DS`, `R_PPC64_GOT16_HA`, `R_PPC64_GOT16_LO`, `R_PPC64_GOT16_HI`, `R_PPC64_GOT16_LO_DS`.
- Dependencies/integration: tests both assembly-time fixup kind selection and object relocation emission, for BE and LE targets.
- Integration role: directly relevant to ABI-correct code generation and linker interoperability, since GOT references must stay relocatable instead of being folded away.
- Risks: relocation-offset regexes are architecture-layout-sensitive, and GOT modifier semantics are easy to regress when refactoring expression handling.
- Study notes: good example of the difference between “encodable immediate syntax” and “must remain a relocation”; even a local `target` label is forced through explicit GOT relocation paths here.
