# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZcmop.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZcmop.td`
- Purpose: defines compressed may-be-operations (`Zcmop`) as inert 16-bit instruction forms.
- Important symbols/configuration: `CMOPInst` template; actual emitted ops only for odd IDs `[3,7,9,11,13,15]`, with comments noting `1` and `5` are reserved as `c.sspush`/`c.sspopchk` aliases elsewhere.
- Dependencies: uses compressed CI encoding space and `HasStdExtZcmop`.
- Integration role: MC support only in this file; semantic use is minimal here, but encoding space is shared with Zicfiss aliases.
- Risks: sparse numbering and alias reuse make namespace/printing priority easy to mishandle across files.
- Study notes: tiny file; main point is that `Zcmop` is partly “real ops” and partly reserved alias space.
