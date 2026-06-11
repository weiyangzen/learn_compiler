# Research: sources/llvm-project/llvm/lib/Target/Xtensa/Disassembler/CMakeLists.txt

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/Disassembler/CMakeLists.txt`
Build wiring for the Xtensa disassembler component. It compiles `XtensaDisassembler.cpp`, links MC disassembly support plus Xtensa descriptor/info libs, and attaches the output to the `Xtensa` component. Study note: this keeps disassembly independent from full codegen, matching LLVM’s usual MC layering.
