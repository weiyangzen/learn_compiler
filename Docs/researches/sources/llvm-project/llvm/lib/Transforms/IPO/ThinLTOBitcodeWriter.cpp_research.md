# Research: sources/llvm-project/llvm/lib/Transforms/IPO/ThinLTOBitcodeWriter.cpp

Source group: `group-006653-6bc5b93c7dfb`
Grouped report: `Docs/researches/groups/group-006653-6bc5b93c7dfb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/ThinLTOBitcodeWriter.cpp`

Purpose: writes ThinLTO bitcode, optionally splitting a module into a regular-LTO “merged” part and a ThinLTO part when type metadata / CFI / WPD constraints require it. It also promotes internal symbols/type IDs so cross-module ThinLTO consumers can reference them safely.

Important symbols/configuration:
- `allowPromotionAlias`: limits inline-asm promotion aliases to conservative symbol characters.
- `promoteInternals`: renames local-linkage globals/functions with `ModuleId`, promotes to external+hidden, updates matching import-side values, and rewrites matching comdats.
- `promoteTypeIds`: externalizes distinct type metadata IDs used by `type_test`, `public_type_test`, `type_checked_load*`, and `MD_type`.
- `simplifyExternals`: drops unused declarations and canonicalizes external function declarations to `void()` unless intrinsic/already-empty.
- `filterModule`: keeps only definitions selected by a predicate, otherwise converts to declarations or erases.
- `cloneUsedGlobalVariables`: copies `llvm.used` / `llvm.compiler.used` membership into cloned modules.
- `mustEmitToMergedModule`: currently special-cases `__cfi_check`.
- `splitAndWriteThinLTOBitcode`: main split path; clones merged module, strips debug info, builds CFI metadata (`cfi.functions`, `aliases`, `symvers`), simplifies externals, builds summary indexes, and writes multi-module bitcode.
- `enableSplitLTOUnit`, `requiresSplit`, `writeThinLTOBitcode`: dispatch between unsplit and split output modes.
- `ThinLTOBitcodeWriterPass::run`: pass-manager entrypoint using `AAManager` and `ModuleSummaryIndexAnalysis`.

Dependencies/integration:
- Tied to ThinLTO summary/index infrastructure (`buildModuleSummaryIndex`, `writeThinLinkBitcodeToFile`), cloning, alias analysis, type metadata utilities, and module symbol table support for asm symvers.
- Integrates closely with Whole Program Devirtualization/CFI: `MD_type`, `MD_associated`, eligible virtual functions, `__cfi_check`, `cfi.functions` named metadata.
- Emits both full backend-consumed bitcode and optional minimized thin-link bitcode, reusing the full-module hash.

Risks:
- Mutates the original module `M` in-place during splitting/promotion; callers must treat the module as transformed after writing.
- Comdat renaming and alias promotion are correctness-sensitive, especially for COFF/asm references.
- `simplifyExternals` intentionally discards detailed function types on declarations; downstream code must rely on call-site casts.
- Split decisions hinge on metadata presence and module IDs; missing `ModuleId` forces fallback to unsplit regular-LTO emission.

Study notes:
- The split model is “keep type-metadata-sensitive objects in merged/full-LTO, leave importable bodies in thin module”.
- `promoteTypeIds` must run before cloning because distinct metadata nodes would diverge across clones.
- The file is a useful map of how LLVM serializes hybrid Regular/ThinLTO state into one bitcode container.
