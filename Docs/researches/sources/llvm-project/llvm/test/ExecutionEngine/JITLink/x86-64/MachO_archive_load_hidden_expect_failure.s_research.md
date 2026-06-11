# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_load_hidden_expect_failure.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_load_hidden_expect_failure.s`
Purpose: negative test for loading an archive into a hidden JITDylib and then referencing its symbol from another JITDylib. `ExtraDefRef` points at `ExtraDef`, and linking with `-hidden-lExtraDef` in named JITDylib `Foo` should leave that symbol invisible here. Integration role: symbol-visibility enforcement when loading archives hidden. Risk: only failure behavior, no `FileCheck`.
