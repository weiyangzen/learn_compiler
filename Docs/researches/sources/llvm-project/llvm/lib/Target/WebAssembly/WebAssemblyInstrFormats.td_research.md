# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrFormats.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrFormats.td`
This is the format substrate for the whole backend. `WebAssemblyInst` carries common metadata (`Inst`, `StackBased`, `IsWasm64`, canonical-disassembly bit), `NI` defines a single concrete instruction, `I` auto-generates matched register and stack forms, and `NRI` is the no-reg-operands convenience wrapper. Integration role is foundational: most `.td` files define instructions through `I`/`NRI`, and the register-vs-stack split underpins the backend’s “register-like MI, stack-like MC” lowering model. Study note/risk: `NI` sets `Defs = [ARGUMENTS]` by default, which explains later special cases like manual rematerialization overrides in `WebAssemblyInstrInfo.cpp`.
