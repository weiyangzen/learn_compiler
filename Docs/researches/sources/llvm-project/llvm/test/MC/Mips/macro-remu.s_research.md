# Research: sources/llvm-project/llvm/test/MC/Mips/macro-remu.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-remu.s`
- Purpose: unsigned `remu` macro expansion coverage on MIPS32.
- Key config: same trap/nontrap matrix as `macro-rem.s`.
- Important symbols: `divu`, `mfhi`, `$tmp0/$tmp1`, scratch `$1`; unlike signed `rem`, divisor `-1` is materialized and used as `0xffffffff`.
- Integration role: checks unsigned remainder semantics and constant handling.
- Risks/study notes: the contrast with `rem` on `-1` is intentional and ABI-visible; `$0` destinations still preserve divide side effects.
