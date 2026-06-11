# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterBanks.td

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterBanks.td`
- Purpose: TableGen declaration of GISel register banks for WebAssembly scalar, vector, and reference types.
- Important symbols/config: banks `I32RegBank`, `I64RegBank`, `F32RegBank`, `F64RegBank`, `V128RegBank`, `EXTERNREFRegBank`, `FUNCREFRegBank`, `EXNREFRegBank`.
- Dependencies/integration: paired with register classes and `WebAssemblyRegisterInfo::getConstrainedRegClassForOperand`; used by GlobalISel register-bank selection.
- Risks/study notes: intentionally minimal; each bank maps one Wasm value family. Any new Wasm value type needs synchronized updates here and in register-class mapping code.
