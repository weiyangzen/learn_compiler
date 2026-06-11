# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-sha.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-sha.s`
Purpose: covers Intel SHA extensions `sha1msg1`, `sha1msg2`, `sha1nexte`, `sha1rnds4`, `sha256msg1`, `sha256msg2`, and `sha256rnds2` with register and memory inputs. Important expectation is uniform scheduling: register forms are `1 uOp / 5 cyc / 1.00 RT`, memory forms `2 uOps / 11 cyc / 1.00 RT`, all on SBPort0 plus load ports; `sha256rnds2` also shows canonicalized duplicated `%xmm0` in the disassembly. Integration role: locks the generic crypto-vector resource model and exact printer normalization for these opcodes. Risk: this file is easy to break with operand-printing changes because `sha256rnds2`’s checked text is less syntactically obvious than the others.
