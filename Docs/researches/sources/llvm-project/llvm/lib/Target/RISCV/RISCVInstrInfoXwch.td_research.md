# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXwch.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXwch.td`
- Purpose: defines WCH vendor compressed memory ops (`qk.c.*`) for byte/halfword loads/stores, including SP-relative forms.
- Important symbols/configuration: `QKStackInst` custom 16-bit format; immediates `uimm5_lsb0`, `uimm6_lsb0`; instructions `QK_C_LBU/SB/LHU/SH` and stack variants `QK_C_LBUSP/SBSP/LHUSP/SHSP`; all gated by `HasVendorXwchc`.
- Dependencies: uses compressed register/memory operand classes (`GPRC`, `GPRCMem`, `SPMem`) and standard load/store scheduler resources.
- Integration role: adds assembler/disassembler support plus `CompressPat` rules that fold ordinary `LBU/SB/LHU/SH` into WCH encodings when operands/immediates match.
- Risks: instruction encoding bits are hand-packed differently across byte vs halfword vs stack forms, so off-by-one/bit-placement mistakes are a natural maintenance hazard.
- Study notes: this file is small and linear; easiest path is instruction defs first, then aliases, then compression patterns.
