# Research: sources/llvm-project/llvm/test/MC/RISCV/insn_xqci.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/insn_xqci.s`
Positive assembly/disassembly tests for Xqci `.insn qc.*` encodings on `riscv32`. It exercises 48-bit custom instructions for immediate arithmetic, register/immediate arithmetic, loads, branches, jumps, and stores, and requires objdump extension mattrs `+xqcilia,+xqcilo,+xqcibi,+xqcilb`; this is the reference for how LLVM surfaces those custom opcodes in both textual and binary tooling.
