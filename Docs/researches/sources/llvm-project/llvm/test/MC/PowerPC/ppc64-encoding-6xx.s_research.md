# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-6xx.s

Source group: `group-006930-ac68abf75f6d`
Grouped report: `Docs/researches/groups/group-006930-ac68abf75f6d_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-6xx.s`
- Purpose: MC encoding regression test for PowerPC 6xx-only instructions, run in both `powerpc64` and `powerpc64le` modes via `llvm-mc --show-encoding` and checked with `FileCheck`.
- Important symbols/configuration: exercises `mfibatu/mfibatl/mtibatu/mtibatl`, `mfdbatu/mfdbatl/mtdbatu/mtdbatl`, and `tlbld/tlbli`; the immediate slot/index values `0..3` are explicitly enumerated.
- Dependencies: depends on LLVM MC’s PowerPC parser/printer and correct big-endian vs little-endian byte emission; FileCheck patterns encode the expected byte order reversal.
- Integration role: validates assembler-side encoding tables for BAT and TLB-management opcodes on the 6xx family, which is ABI/toolchain-relevant for low-level firmware and kernel code.
- Risks: coverage is narrow and positive-only; it checks exact encodings for selected register/index combinations but not operand rejection, aliases, or disassembly round-trips.
- Study notes: the file is structured as paired BE/LE assertions for the same logical opcode, making it useful for spotting which bits vary with BAT index versus opcode family.
