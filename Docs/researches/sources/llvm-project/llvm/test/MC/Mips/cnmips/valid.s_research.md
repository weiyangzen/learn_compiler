# Research: sources/llvm-project/llvm/test/MC/Mips/cnmips/valid.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cnmips/valid.s`
Purpose: positive encoding coverage for a broad Octeon instruction subset. Important symbols/configuration: includes `baddu`, `bbit*`, `cins/cins32`, `dmtc2/dmfc2`, `dmul`, `dpop`, `exts/exts32`, `mtm*/mtp*`, `pop`, `seq/snei`, `sync*`, `v3mulu`, `vmm0`, and `vmulu`, plus alias forms with omitted operands. Integration role: reference file for CNMIPS opcode selection and alias expansion; risk is encoding drift or alias parser regressions.
