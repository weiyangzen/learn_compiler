# Research: sources/llvm-project/llvm/lib/Transforms/Utils/ModuleUtils.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/ModuleUtils.cpp`
Purpose: shared module-level helpers for ctor/dtor lists, used lists, sanitizer ctor creation, KCFI tagging, embedded buffers, unique module IDs, comdat filtering, and ifunc lowering.

Important symbols/configuration: `appendToGlobalArray()`/`transformGlobalArray()` rebuild `llvm.global_ctors` and `llvm.global_dtors`; `appendToUsedList()`/`removeFromUsedList()` manage `llvm.used` and `llvm.compiler.used`; `setKCFIType()` derives hashes from module flags like `kcfi`, `kcfi-hash`, `kcfi-offset`, and `cfi-normalize-integers`; sanitizer helpers create init decls/ctors and optional weak-entry/version-check logic.

Dependencies/integration: heavy IR construction via `IRBuilder`, metadata via `MDBuilder`, hashing via `MD5`, KCFI hashing via `KCFIHash.h`, and linkage-sensitive mutation of globals/functions. `lowerGlobalIFuncUsersAsGlobalCtor()` integrates with loaders/codegen assumptions by replacing ifunc users with a ctor-initialized function-pointer table.

Risks: many helpers delete and recreate globals, so callers must not hold stale pointers; ifunc lowering only handles instruction users and parameterless resolver functions, leaving constant-expression users/unusual resolvers as unhandled; `getUniqueModuleId()` falls back to exported symbol names and returns empty if none qualify.

Study notes: this file is a grab-bag of low-level building blocks used by sanitizer, codegen-adjacent, and LTO-style utilities. The ctor/dtor rebuild pattern is reused repeatedly.
