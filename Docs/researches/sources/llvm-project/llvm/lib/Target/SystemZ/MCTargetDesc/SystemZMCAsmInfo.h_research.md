# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCAsmInfo.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCAsmInfo.h`
Purpose: declarations for ELF/GOFF asm-info classes and the SystemZ specifier namespace. Important symbols: dialect enum `AD_GNU`/`AD_HLASM`; `SystemZ::Specifier` values cover ELF/TLS forms (`S_GOT`, `S_PLT`, `S_TLSGD`, etc.) plus HLASM address-constant forms (`S_RCon`, `S_VCon`, `S_QCon`). Dependencies/integration: these specifiers are consumed by asm printing, constant-pool lowering, GOFF ADA emission, and TLS fixup printing. Risks/study notes: the enum spans both ELF and GOFF concepts, so users must know which subset is valid in each output mode.
