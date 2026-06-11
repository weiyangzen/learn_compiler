# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/cntp.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/cntp.s`
Positive encoding file for `cntp`, covering `pn*.b/.h/.s/.d`, valid patterns `vlx2` and `vlx4`, and 64-bit destinations including `xzr`. It checks feature gating for `+sve2p1` or `+sme2`, bytes, objdump, and re-disassembly.

Integration role: exact-byte coverage for predicate-count operations. Study note: the suffix on `pn` changes element size, while the pattern operand changes the scaling mode.
