# Research: sources/llvm-project/llvm/lib/Target/X86/X86GlobalBaseReg.cpp

Source group: `group-006617-60e0f8310c19`
Grouped report: `Docs/researches/groups/group-006617-60e0f8310c19_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86GlobalBaseReg.cpp`

Implements the pass that materializes the PIC global base register for X86 functions that need one, mainly for 32-bit PIC and some 64-bit GOT setups.

Important symbols/configuration:
- `X86GlobalBaseRegLegacy` is the legacy `MachineFunctionPass`; `X86GlobalBaseRegPass::run` is the new-pass-manager entry point. Both forward to `initGlobalBaseReg`.
- `initGlobalBaseReg` is the real implementation. It exits unless the target is position-independent and `X86MachineFunctionInfo::getGlobalBaseReg()` is nonzero.
- 64-bit lowering:
  - Large code model: builds `LEA` of PIC base symbol, `MOV64ri` of `_GLOBAL_OFFSET_TABLE_` with `MO_PIC_BASE_OFFSET`, then `ADD64rr`.
  - Other code models: single RIP-relative `LEA64r` of `_GLOBAL_OFFSET_TABLE_`.
- 32-bit lowering:
  - Uses `MOVPC32r` to materialize PC.
  - For GOT PIC style, follows with `ADD32ri` of `_GLOBAL_OFFSET_TABLE_` using `MO_GOT_ABSOLUTE_ADDRESS`.
- The pass preserves CFG only; it inserts instructions at the start of the first MBB.

Dependencies and integration role:
- Uses `X86TargetMachine`, `X86Subtarget`, `X86InstrInfo`, `X86MachineFunctionInfo`, and `MachineRegisterInfo`.
- This is a narrow codegen-preparation pass enabling later PIC-addressed references to rely on a valid global base register.

Risks:
- Behavior is tightly coupled to PIC style, code model, and 32/64-bit mode.
- Large-code-model logic assumes specific symbol forms and temporary virtual register usage; relocation semantics are easy to break.
- The operand on `MOVPC32r` is intentionally “ignored by asm printer” and used by JIT paths, so it has hidden non-obvious consumers.

Study notes:
- Read this alongside any X86 PIC/GOT lowering that consumes `GlobalBaseReg`; this file only initializes the register, not its later uses.
- The distinction between `PC`, `GlobalBaseReg`, and temporary `PBReg`/`GOTReg` is central to understanding the generated sequences.
