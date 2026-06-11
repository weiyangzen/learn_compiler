# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-bmi1.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-bmi1.s`
Purpose: generic resource test for BMI1 scalar integer ops: `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt` in 16/32/64-bit and register/memory forms. Important scheduler distinctions are visible: `andn`/`bls*` are cheap (`1 uOp / 1 cyc / 0.33 RT`), `bextr` is heavier (`2 uOps / 2 cyc / 1.00 RT`), and `tzcnt` is latency-oriented (`1 uOp / 3 cyc / 1.00 RT`); memory forms consistently add load cost and ~5 cycles. Integration role: pins down how llvm-mca models bit-manipulation primitives on the generic x86-64 CPU. Risk: aliases are canonicalized in checks (`andnl`, `bextrl`, etc.), so mnemonic-printing changes can break the test even if scheduling stays constant.
