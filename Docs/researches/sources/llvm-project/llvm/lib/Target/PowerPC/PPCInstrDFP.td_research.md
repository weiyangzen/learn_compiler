# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrDFP.td

Source group: `group-006548-219124b8b484`
Grouped report: `Docs/researches/groups/group-006548-219124b8b484_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrDFP.td`
- Purpose: defines Decimal Floating Point instruction encodings for PowerPC, including arithmetic, comparisons, quantum adjustment, conversions, format operations, and test instructions.
- Configuration is explicit: the whole file is under `hasNoSchedulingInfo = 1`, with a major split between exception-raising ops (`mayRaiseFPException = 1`) and non-exception format/test ops. There is also a `HasP10Vector` gate for `DCFFIXQQ`/`DCTFIXQQ`.
- Important symbols: arithmetic `DADD/DSUB/DMUL/DDIV` and `*Q` variants; compares `DCMPU/DCMPO` and `*Q`; adjustment/rounding ops `DQUAI`, `DQUA`, `DRRND`, `DRINTX`, `DRINTN`; conversions `DCTDP`, `DCTQPQ`, `DCFFIX`, `DCTFIX`, `DRSP`, `DRDPQ`; format/test ops like `DENBCD`, `DDEDPD`, `DXEX`, `DIEX`, `DSCLI`, `DTSTDC`, `DTSTEX`, `DTSTSFI`.
- Register classes show two execution widths: scalar DFP uses `f8rc`, quad/paired forms use `fpairrc`, and the P10 vector-assisted conversions cross into `vrrc`.
- Integration role: this file is mostly instruction-definition surface rather than rich DAG-pattern lowering; it provides the assembler/codegen vocabulary the rest of the PPC backend can select when DFP support is enabled.
- Risks: no scheduling model means performance-sensitive reasoning cannot come from this file; mixed scalar/pair/vector operand classes and many near-identical opcode families make form-selection mistakes easy.
- Study notes: separate the file into three mental groups: arithmetic/compare, conversion/quantum-adjustment, and test/format instructions; then track where scalar `59`-form ops differ from paired `63`-form ops.
