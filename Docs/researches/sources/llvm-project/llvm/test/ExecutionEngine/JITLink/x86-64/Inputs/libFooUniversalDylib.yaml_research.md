# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/libFooUniversalDylib.yaml

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/libFooUniversalDylib.yaml`
Purpose: synthetic universal Mach-O dylib with x86_64 and arm64 slices, both exporting `_foo`. Integration role: verifies `-weak_library` can consume a fat/universal binary and select the proper slice. Important structure includes full load commands, export trie, symtab, unwind info, and chained fixups for both architectures. Risk: fixture complexity is high; failures may reflect YAML/schema changes as much as linker behavior.
