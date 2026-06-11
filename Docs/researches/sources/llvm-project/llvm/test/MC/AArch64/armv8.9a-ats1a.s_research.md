# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-ats1a.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-ats1a.s`
Disassembly/assembly round-trip test for new `at` translation instructions `s1e1a`, `s1e2a`, and `s1e3a`. It validates raw encodings, object disassembly text, and re-encoding through the disassembler pipeline. Study note: unlike many other files, this one does not feature-gate and focuses on mnemonic recognition in the existing system-instruction space.
