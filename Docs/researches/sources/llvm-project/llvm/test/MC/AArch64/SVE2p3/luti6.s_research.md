# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/luti6.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/luti6.s`
- Purpose: positive MC test for `luti6` 8-bit and 16-bit lookup-table reads.
- Important symbols/configuration: 8-bit form is `luti6 zd.b, { zn.b, zn+1.b }, zm`; 16-bit form is `luti6 zd.h, { zn.h, zn+1.h }, zm[idx]`. Feature gating differs slightly: byte form requires `sve2p3`, halfword form accepts `sme2p3 or sve2p3`.
- Dependencies/integration: standard encode/decode/object pipeline coverage.
- Risks/study notes: the differing feature diagnostic text between byte and halfword cases is notable and likely tied to instruction availability rules in the backend tables.
