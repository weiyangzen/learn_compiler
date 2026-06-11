# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrInfo.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrInfo.td`
This is the master instruction-definition file. It declares feature predicates (`HasSIMD128`, `HasGC`, `HasTailCall`, `HasNontrappingFPToInt`, etc.), wasm-specific SDNode types/nodes, operand kinds, instruction mapping tables (`getStackOpcode`, `getRegisterOpcode`, `getWasm64Opcode`), then defines core argument/local/global/const instructions before including the domain-specific `.td` fragments. Important integration points are the `ARGUMENT` and `LOCAL` multiclasses, the `WebAssemblyWrapper`/`WrapperREL` address-materialization patterns, and PIC vs non-PIC / addr32 vs addr64 selection rules. Risks/study notes: global operands are partly modeled as pointers for PIC convenience (`global_op64` comment), locals/globals carry side effects through `mayLoad`/`mayStore`, and much of wasm-specific ABI behavior starts here before being specialized by the included files.
