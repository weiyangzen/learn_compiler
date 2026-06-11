# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXMips.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXMips.td`
- Purpose: defines MIPS-branded RISC-V vendor extensions for execution-control barriers, prefetch, conditional move, and paired load/store operations.
- Important symbols/config: custom operands `uimm7_lsb000`, `uimm9`, `AddrRegImm9`; custom formats `LDPFormat`, `LWPFormat`, `SDPFormat`, `SWPFormat`, `Mips_prefetch_ri`, and `MIPSExtInst_ri`.
- Dependencies: feature-gated by `HasVendorXMIPSEXECTL`, `HasVendorXMIPSCBOP`, `HasVendorXMIPSCMov`, `HasVendorXMIPSLSP`, plus selector predicate `UseMIPSCCMovInsn`; uses standard LLVM intrinsics for pause/ihb/ehb and `prefetch`.
- Integration role: maps LLVM intrinsics and generic `prefetch`/`select` patterns onto custom instructions; paired memory ops add nonstandard multi-register load/store encodings with explicit scheduling.
- Risks/study notes: prefetch is modeled as both load and store-capable, which is intentional for conservatism but affects analysis; pair formats are hand-packed and easy to break; `MIPS_CCMOV` lowering depends on `UseMIPSCCMovInsn`, not merely the ISA predicate.
