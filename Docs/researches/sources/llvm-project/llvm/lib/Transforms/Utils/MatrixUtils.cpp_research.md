# Research: sources/llvm-project/llvm/lib/Transforms/Utils/MatrixUtils.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/MatrixUtils.cpp`
Purpose: creates tiled loop nests for matrix lowering utilities.

Important symbols/configuration:
- `TileInfo::CreateLoop` synthesizes a canonical three-block loop (`header`, `body`, `latch`) with an `i64` induction variable, step/bound compare, branch weights, DT updates, and `LoopInfo` membership updates.
- `TileInfo::CreateTiledLoops` stacks three such loops for columns, rows, and inner dimension, wiring child-loop relationships and storing headers/latches/indices into `ColumnLoop`, `RowLoop`, and `KLoop`.
- External `ProfcheckDisableMetadataFixes` disables branch-weight emission.

Dependencies:
- Requires `DomTreeUpdater`, `LoopInfo`, `IRBuilder`, and profiling metadata helpers.

Integration role:
- Shared construction primitive for matrix intrinsic lowering or tiled code generation passes.

Risks:
- `CreateLoop` assumes the preheader already ends in an unconditional branch and rewires it directly.
- Induction variable type is hardcoded to `i64`; callers must ensure bounds/steps are provided consistently.
- Loop exit condition is `Inc != Bound`, so correctness depends on exact step/bound pairing rather than a generic `<` comparison.

Study notes:
- This is a skeleton builder, not a full matrix transform: it creates loop structure and exposes insertion points/IVs for a caller to fill.
