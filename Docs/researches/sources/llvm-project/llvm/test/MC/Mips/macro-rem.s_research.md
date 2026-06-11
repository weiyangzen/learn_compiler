# Research: sources/llvm-project/llvm/test/MC/Mips/macro-rem.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-rem.s`
- Purpose: signed `rem` macro expansion test on MIPS32 with and without trap-on-div-zero mode.
- Key config: `-mattr=+use-tcc-in-div` toggles `teq` vs `bnez`+`break`.
- Important symbols: `div`, `mfhi`, temp labels `$tmp0/$tmp1`, scratch `$1`, `move` optimization for divisors `1` and `-1`.
- Integration role: validates signed remainder pseudo semantics for register/register and register/immediate forms.
- Risks/study notes: signed special-casing differs from unsigned `remu`: divisor `-1` collapses to zero remainder here.
