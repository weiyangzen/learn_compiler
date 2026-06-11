# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCTargetDesc.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCTargetDesc.h`
- Purpose: public MC target-desc declarations plus generated enum exports.
- Important symbols: factories `createLoongArchMCCodeEmitter`, `createLoongArchAsmBackend`, `createLoongArchELFObjectWriter`; generated register/instruction/subtarget enums.
- Dependencies: `MCTargetOptions`, generated `.inc` files.
- Integration role: umbrella include used across MC/backend code to access target enums and component factories.
- Risks: generated enum declarations are ABI-like glue; include-order mistakes or mismatched generated files would ripple widely.
