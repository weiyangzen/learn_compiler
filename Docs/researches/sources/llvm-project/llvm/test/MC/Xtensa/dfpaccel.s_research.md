# Research: sources/llvm-project/llvm/test/MC/Xtensa/dfpaccel.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/dfpaccel.s`
This file requires `+dfpaccel` and tests `rur/wur` access to `f64r_lo`, `f64r_hi`, and `f64s`. Integration role is extension CSR exposure rather than datapath instruction coverage. Risk is low; the key correctness point is the register-number mapping and alias normalization.
