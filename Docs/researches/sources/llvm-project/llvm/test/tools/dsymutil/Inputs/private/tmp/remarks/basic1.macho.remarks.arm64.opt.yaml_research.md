# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/basic1.macho.remarks.arm64.opt.yaml

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/basic1.macho.remarks.arm64.opt.yaml`
Optimization-remark fixture for `basic1.c` on `arm64`: it records one missed inline (`foo` unavailable), zero stack bytes, and a one-instruction `main` ending in `TCRETURNdi`. It feeds dsymutil remark-linking tests; the key risk is brittle dependence on exact pass names, debug locations, and ARM64 opcode spelling.
