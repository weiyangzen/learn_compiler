# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-memsys.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-memsys.s`
- Purpose: tests Armv9.7-A memory-system additions, mixing contention-management hints, LSCP pair ops, and TLB-ID registers.
- Important symbols/configuration: feature gate is `-mattr=+lscp`; covers `shuh`, `shuh ph`, `stcph`, `ldap`, `ldapp`, `stlp`, `VTLBID{0..3}_EL2`, `VTLBIDOS{0..3}_EL2`, and `TLBIDIDR_EL1`.
- Dependencies: assembler/disassembler checks with and without `+lscp`; `CHECK-UNKNOWN` expects unknown decode for LSCP-only opcodes when disassembled without the feature.
- Integration role: validates both instruction aliases and new sysregs tied to LSCP/TLB identification support.
- Risks/study notes: feature use is somewhat mixed in one file; some sysreg accesses lack explicit “requires lscp” error checks, so this is stronger on encoding stability than on uniform gating behavior.
