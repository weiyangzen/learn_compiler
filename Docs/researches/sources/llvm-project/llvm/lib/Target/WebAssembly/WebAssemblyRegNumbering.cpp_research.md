# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegNumbering.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegNumbering.cpp`
- Purpose: assigns final WebAssembly local/register numbers (`WAReg`) to virtual registers.
- Important symbols/config: pass `WebAssemblyRegNumbering`; uses `WebAssemblyFunctionInfo::initWARegs`, `setWAReg`, `getParams`, `isVRegStackified`; stackified regs are encoded as `INT32_MIN | index`.
- Dependencies/integration: consumes entry `ARGUMENT_*` pseudo-instructions for live-in numbering, then numbers remaining used vregs after parameter slots. Later MC lowering queries this numbering.
- Risks/study notes: numbering policy is simple first-use order, not frequency-optimized. Stackified “registers” are not real locals; the negative encoding is a private contract with later emission logic.
