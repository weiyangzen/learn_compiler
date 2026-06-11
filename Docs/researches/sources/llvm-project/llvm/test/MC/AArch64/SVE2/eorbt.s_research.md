# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/eorbt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eorbt.s`
Purpose: positive MC/disassembly coverage for `eorbt` across `.b/.h/.s/.d`, plus a legal `movprfx` prefix case. Important config is the multi-path `RUN` matrix: accept with `+sve2` and `+sme`, reject without features, round-trip through `llvm-objdump`, and show `<unknown>` when disassembling without SVE2. Integration role is backend encoding/feature-gating regression coverage for bytes like `0x451f9020`; main risk is brittleness to encoding or feature-diagnostic wording changes. Study note: this file demonstrates that `eorbt` is shared between SVE2 and SME, and that unpredicated `movprfx` is considered compatible here.
