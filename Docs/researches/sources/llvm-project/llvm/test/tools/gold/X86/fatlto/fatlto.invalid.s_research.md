# Research: sources/llvm-project/llvm/test/tools/gold/X86/fatlto/fatlto.invalid.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/gold/X86/fatlto/fatlto.invalid.s`
Negative test input for gold LTO: it emits a `.llvm.lto` section with an invalid bitcode signature string. The purpose is strict error-path coverage, so the malformed magic is the key symbol/configuration.
