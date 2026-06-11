# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/lit.local.cfg

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/lit.local.cfg`
lit configuration gate for dsymutil X86 tests: disables the directory when `X86` is not in `config.root.targets`, adds LSAN suppressions when sanitizers are enabled, and recognizes `.test`, `.cpp`, `.m`, `.s`. This is test-harness glue; the risk is environment-dependent sanitizer noise.
