# Research: sources/llvm-project/llvm/test/MC/ARM/clrm-asm.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/clrm-asm.s`
- Purpose: assembler test for `clrm` register-list parsing, canonical ordering, and encoding.
- Important symbols/config: `thumbv8.1m.main-none-eabi`; checks compact and full register sets including `lr`/`apsr`, and rejects `sp`/`r13`; verifies unordered input prints canonically without an ordering error.
- Dependencies/integration: exercises register-list normalization and special handling of APSR in the ARM parser/encoder.
- Risks/study notes: semantic rule is not simple ascending textual order; the assembler canonicalizes acceptable sets, so list normalization logic matters more than source order.
