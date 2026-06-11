# Research: sources/llvm-project/llvm/test/MC/X86/tbm-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/tbm-att.s`
Purpose: broad AT&T encoding coverage for TBM instructions like `bextr`, `blcfill`, `blci`, `blcic`, `blcmsk`, `blcs`, `blsfill`, `blsic`, `t1mskc`, and `tzmsk`, in both 32/64-bit register and memory forms. Important symbols: immediate `2814` for `bextr`, plus final address-size-prefix cases using `%edi` in long mode. Integration role: niche BMI/TBM instruction-table and prefix coverage; risk is mnemonic-table rot or incorrect address-size override on memory forms.
