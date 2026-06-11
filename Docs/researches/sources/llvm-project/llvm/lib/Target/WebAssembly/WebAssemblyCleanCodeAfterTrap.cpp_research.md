# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyCleanCodeAfterTrap.cpp

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyCleanCodeAfterTrap.cpp`
- Purpose: `WebAssemblyCleanCodeAfterTrap` removes machine instructions that appear after a terminating trap in a basic block, preventing invalid wasm due to code after `unreachable`.
- Important symbols/configuration: it scans each `MachineBasicBlock`, sets `HasTerminator` when it sees an instruction with `MCID::Trap` and `isTerminator()`, collects following instructions into `RemoveMI`, then erases them.
- Dependencies: uses only generic machine IR utilities plus `WebAssembly.h` / `WebAssemblyUtilities.h`; there is no CFG rewrite or target-specific opcode logic beyond the trap property.
- Integration role: this is a late cleanup pass guarding wasm validation after `llvm.trap` lowering to `unreachable`, since wasm rejects instructions after a terminator in a block.
- Risks: the pass assumes “trap terminator implies everything after it is dead”. That is correct for valid machine IR, but any pass that intentionally leaves pseudo/debug constructs after terminators would need to ensure they are excluded or already removed.
- Study notes: the implementation is intentionally narrow and easy to audit; the key detail is that it matches on MCInstrDesc trap metadata, not a specific wasm opcode.
