# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/rcpc-immo-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/rcpc-immo-instructions.s`
This small input file targets RCpc immediate-offset acquire/release instructions, mainly `LDAPUR*` loads and `STLUR*` stores across word, xword, byte, and halfword forms plus sign-extending variants. Its purpose is to pin support for this memory-ordering subset without noise from unrelated addressing modes. Coverage is intentionally shallow, so it is best read as a feature smoke test and not a full concurrency-instruction matrix.
