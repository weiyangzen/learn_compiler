# Research: sources/llvm-project/llvm/test/MC/Mips/mips-pdr.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-pdr.s`
- Purpose/coverage: positive end-to-end test for `.ent/.frame/.mask/.fmask/.end` emission, both as pretty-printed assembly and as object-file `.pdr` contents plus relocations.
- Integration/risk/study notes: validates `.pdr` section size/data layout and `.rel.pdr` relocations against `.text` and `_global_foo`; this is ABI-relevant metadata coverage, not just parser coverage, and failures can break debugger/unwinder consumers.
