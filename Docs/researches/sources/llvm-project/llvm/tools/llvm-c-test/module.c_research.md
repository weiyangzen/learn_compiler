# Research: sources/llvm-project/llvm/tools/llvm-c-test/module.c

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-c-test/module.c`
Purpose: shared module loader plus simple bitcode/module inspection commands. Important symbols: `llvm_load_module` with old/new and lazy/eager parser branches, `diagnosticHandler` for the “new” path, `llvm_module_dump`, `llvm_module_list_functions`, and `llvm_module_list_globals`. Dependencies: LLVM C bitreader plus printing/introspection APIs. Integration role: foundational utility for other `llvm-c-test` commands and direct smoke tests for parse/listing behavior. Risks/study notes: cleanup differs between lazy and eager paths; old parser APIs use `msg` strings while the new ones rely on context diagnostics; function call detection fetches the last operand as callee, which reflects older call instruction conventions.
