# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1b.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1b.s`
Purpose: positive coverage for `ldnt1b` in both shorthand (`ldnt1b z0.s, ...`) and explicit-list (`ldnt1b { z0.s }, ...`) spellings, with optional scalar offset `x0/xzr` and `.s/.d` destination widths. Integration role is broad syntax/encoding coverage for non-temporal gather loads plus SVE2-only gating. Risk is text-rendering sensitivity because objdump canonicalizes some `xzr` forms away. Study note: `CHECK-INST` proves LLVM accepts both source spellings but disassembles canonically with braces.
