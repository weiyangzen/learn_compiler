# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyArgumentMove.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyArgumentMove.cpp`
- Purpose: machine pass that repositions `ARGUMENT_*` pseudos to the top of the entry block after scheduling.
- Important logic: scans entry block for the first non-argument instruction, then splices any later argument pseudos back before that point.
- Integration/risk/study notes: this is a workaround for LLVM not modeling virtual live-ins directly; it assumes all argument pseudos belong in the entry block and only repairs that block.
