# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fdot-diagnostics.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fdot-diagnostics.s`
Purpose: negative tests for SME2 `fdot` operand validation.

Important symbols/configuration: cases cover ZA select register range (`w8`-`w11` only), select offset range `[0,7]`, indexed lane range `[0,3]`, and restricted source register range `z0.h..z15.h` for some indexed forms. `RUN` uses `not llvm-mc ... -mattr=+sme2`.

Dependencies: `llvm-mc`, `FileCheck`, SME2 parsing rules.

Integration role: anchors front-end diagnostics for ZA tile selection semantics and restricted-vector rules on `fdot`.

Risks/study notes: there are both lane-indexed and non-lane forms here; the restricted-register requirement applies specifically to the indexed source form in the test surface shown. Error text is precise and should not be collapsed to generic matcher failures.
