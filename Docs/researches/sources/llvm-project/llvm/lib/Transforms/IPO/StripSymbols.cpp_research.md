# Research: sources/llvm-project/llvm/lib/Transforms/IPO/StripSymbols.cpp

Source group: `group-006653-6bc5b93c7dfb`
Grouped report: `Docs/researches/groups/group-006653-6bc5b93c7dfb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/StripSymbols.cpp`

Purpose: implements several IPO passes that strip symbol names, debug intrinsics/metadata, and dead call-graph profile metadata from an LLVM `Module`. It is destructive by design: readability and some metadata-driven tooling are intentionally reduced to mimic `strip`-style postprocessing.

Important symbols/configuration:
- `StripGlobalConstants`: hidden CLI flag controlling whether dead debug compile units referencing constant globals are removed aggressively.
- `OnlyUsedBy`, `RemoveDeadConstant`: local dead-constant cleanup helpers used after deleting debug intrinsics.
- `StripSymtab`, `StripTypeNames`, `StripSymbolNames`: remove local/global value names and named struct type names, optionally preserving `llvm.dbg*`.
- `findUsedValues`: preserves symbols referenced by `llvm.used` / `llvm.compiler.used`.
- `stripDebugDeclareImpl`: erases `llvm.dbg.declare` calls and recursively deletes now-dead constant/instruction operands.
- `stripDeadDebugInfoImpl`: recomputes live `DIGlobalVariableExpression` and `DICompileUnit` sets, rewrites `llvm.dbg.cu`, and drops dead debug globals/CUs.
- Pass entrypoints: `StripSymbolsPass`, `StripNonDebugSymbolsPass`, `StripDebugDeclarePass`, `StripDeadDebugInfoPass`, `StripDeadCGProfilePass`.

Dependencies/integration:
- Uses LLVM IR/debug metadata APIs (`DebugInfoFinder`, `NamedMDNode`, `Module::getModuleFlag`, `Intrinsic::getDeclarationIfExists`) and local cleanup utilities (`RecursivelyDeleteTriviallyDeadInstructions`).
- Preserves only `CFGAnalyses` for most passes; `StripDeadCGProfilePass` returns `none()` when it mutates module flags.

Risks:
- Name stripping intentionally breaks human readability and may impact consumers that depend on internal symbol/type names.
- `RemoveDeadConstant` only destroys certain constant kinds and skips non-local globals/functions; incomplete cleanup is possible by design.
- Debug cleanup depends on current metadata graph shape; subtle DI evolution can change liveness behavior.
- `StripDeadCGProfilePass` only filters null-containing edges from `"CG Profile"` metadata; malformed but non-null entries survive.

Study notes:
- Good file for understanding LLVM’s split between IR symbol tables, type names, intrinsics, and named metadata.
- The `llvm.used` preservation path is the main guard against stripping symbols that still matter for linkage/tooling.
- `stripDeadDebugInfoImpl` is conservative: it rebuilds liveness from functions/instructions rather than trusting older CU/global lists.
