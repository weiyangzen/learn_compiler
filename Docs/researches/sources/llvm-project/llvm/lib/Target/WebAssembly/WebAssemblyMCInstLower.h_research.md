# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMCInstLower.h

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMCInstLower.h`
- Purpose: declares the `WebAssemblyMCInstLower` helper used by asm printing to convert `MachineInstr` to `MCInst`.
- Important symbols/config: owns `MCContext &Ctx` and `WebAssemblyAsmPrinter &Printer`; private helpers for symbol lowering and type-index/signature lowering; public entrypoint `lower`.
- Dependencies/integration: interface depends on Wasm binary types (`wasm::ValType`), `MachineInstr`, `MachineOperand`, and `MCInst`.
- Risks/study notes: the header exposes only lowering APIs; signature/type-index creation details are intentionally encapsulated in the `.cpp`, so callers rely on it to preserve Wasm symbol/signature invariants.
