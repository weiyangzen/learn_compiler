# Research: sources/llvm-project/llvm/lib/Transforms/Utils/MetaRenamer.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/MetaRenamer.cpp`
Purpose: module/function renaming utility that obscures original IR names after reduction. It can rename functions, globals, aliases, structs, arguments, basic blocks, and non-void instructions, or only instruction results via `-rename-only-inst`.

Important symbols/configuration: hidden CLI flags `rename-exclude-*-prefixes` define comma-separated skip lists; `RenameOnlyInst` switches to instruction-only mode; `metaNames[]`, `PRNG`, and `Renamer` generate deterministic metasyntactic names from a seed derived from `ModuleIdentifier`. `MetaRenameOnlyInstructions()`, `MetaRename(Function&)`, and `MetaRename(Module&, GetTLI)` are the main entry points.

Dependencies/integration: depends on `TargetLibraryInfo` to avoid renaming library calls and intrinsics, `TypeFinder` to enumerate struct types, and new PM plumbing in `MetaRenamerPass::run()`. It preserves analyses unconditionally.

Risks: preservation is optimistic if downstream users cache symbol names; exclusion parsing stops on an empty token, so malformed comma lists can silently truncate; struct/function renaming is deterministic but not collision-free in a semantic sense, relying on LLVM symbol uniquing. `main` is intentionally preserved for `lli`.

Study notes: useful to compare with passes that depend on symbol identity; note the explicit skip of `llvm.*`, names beginning with byte `1`, intrinsics, and libfuncs.
