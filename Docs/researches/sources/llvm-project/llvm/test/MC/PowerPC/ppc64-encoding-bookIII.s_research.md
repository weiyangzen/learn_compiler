# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-bookIII.s

Source group: `group-006930-ac68abf75f6d`
Grouped report: `Docs/researches/groups/group-006930-ac68abf75f6d_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-bookIII.s`
- Purpose: Book III privileged/system-instruction encoding test for MSR/SPR access, SLB/TLB management, return-from-interrupt variants, interrupt-enable writes, PMR access, and a few cache/TLB helper ops.
- Important symbols/configuration: exercises `hrfid`, `mtmsr/mtmsrd/mfmsr`, `mfsprg/mtsprg` and specialized aliases `mfsprg4..7` / `mtsprg4..7`, system registers like `dec`, `pvr`, `sdr1`, `srr0/1`, SLB ops (`slbie/slbmte/slbmfee/slbmfev/slbia/slbfee.`), TLB ops (`tlbsync`, `tlbiel`, `tlbie`, `tlbilx*`, `tlbre`, `tlbwe`, `tlbivax`, `tlbsx`), and PMR ops (`mfpmr/mtpmr`).
- Dependencies: depends on assembler recognition of privileged mnemonics and alias spellings, and on FileCheck for endian-sensitive byte assertions.
- Integration role: protects encoding tables for privileged instructions used by OS, hypervisor, and firmware code, where operand bit placement is easy to regress.
- Risks: the `NOT-CHECK-*` comments around generic `mtsprg` forms mean those lines are present as documentation/examples but are not actually asserted; the test does not check error behavior for invalid SPR numbers or privilege restrictions.
- Study notes: this file is especially useful for understanding how LLVM models convenience aliases around SPR numbers 260-263 and how single-operand forms like `tlbilxva %r5` imply a zero first register.
