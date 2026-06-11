# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sop2.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sop2.s`
- Purpose: MC encoding/diagnostic coverage for AMDGPU `SOP2` scalar ALU instructions across `SI/CI`, `VI/GFX8-9`, `GFX9`, and `GFX10`.
- Important symbols/config: `RUN` lines vary `-mcpu` and use positive encoding checks plus negative `-filetype=null` diagnostics. Prefixes like `SICI`, `GFX89`, `GFX9`, `GFX10`, `NOSICIVI`, `NOGFX9` partition expected behavior by ISA generation.
- Dependencies: `llvm-mc` assembler/disassembler printing and `FileCheck`; instruction support depends on GPU-specific register files (`null`, high SGPRs like `s101`, trap/temp regs indirectly via target rules).
- Integration role: Guards opcode number drift, literal encoding rules, register availability, and feature gating for newer scalar ops such as `s_lshl*_add_u32`, `s_mul_hi_*`, `s_endpgm`-adjacent branch/fork forms.
- Risks: Dense opcode table means easy off-by-one regressions between generations; tests also encode ABI-sensitive register availability changes (`s102` only on newer GPUs, `null` acceptance only where supported).
- Study notes: Watch the systematic opcode renumbering between `SICI` and `GFX89`, and the mix of “same mnemonic, different opcode” vs “instruction not supported on this GPU”.
