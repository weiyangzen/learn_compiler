# Research: sources/llvm-project/llvm/test/MC/Mips/mips64/valid.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64/valid.s`
Purpose: broad positive conformance suite for base MIPS64 assembly, aliasing, fixups, instruction printing, and encodings.
Important symbols/configuration: `llvm-mc ... -show-encoding -show-inst -mcpu=mips64`; covers integer, FP, branch, trap, load/store, CP0/CP1, aliases (`move`, `not`, `neg`, `dsubi`), relocation operands `%hi/%lo`, and `MCInst` printer names.
Dependencies/integration: central end-to-end test of parser, alias lowering, encoder, fixups, instruction printer, and ABI-sensitive relocation syntax.
Risks: huge surface area means failures can be hard to localize; some checks depend on printer exact spelling and temporary label names.
Study notes: especially useful for understanding canonicalization rules: many pseudos are expected to print as real instructions (`add` -> `addi`, `l.s` -> `lwc1`, `s.s` -> `swc1`).
