# Research: sources/llvm-project/llvm/test/tools/llvm-ml/include_by_env_var_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/include_by_env_var_errors.asm`
Purpose: negative tests for missing include resolution and for `/X` disabling env include paths. Important symbols/configuration: expects missing-file diagnostic and later invalid mnemonic `push_pop` because macro inclusion failed. Dependencies/integration: checks both file search policy and failure propagation into parsing. Risks/study notes: `/X` is effectively “ignore INCLUDE env”, and this file proves it.
