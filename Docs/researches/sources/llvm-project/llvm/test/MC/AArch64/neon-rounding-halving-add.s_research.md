# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-rounding-halving-add.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-rounding-halving-add.s`
Purpose: validates signed and unsigned rounding-halving add instructions `srhadd` and `urhadd`. Important configuration is minimal `+neon`; symbols are the usual `.8b/.16b/.4h/.8h/.2s/.4s` arrangement grid. Integration role is arithmetic opcode coverage adjacent to plain halving add/sub; risk is no subtract counterpart in this file and no diagnostics. Study note: compare directly with `neon-halving-add-sub.s` to isolate the extra rounding bit in the opcode.
