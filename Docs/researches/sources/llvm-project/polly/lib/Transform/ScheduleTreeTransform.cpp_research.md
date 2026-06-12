# Research: sources/llvm-project/polly/lib/Transform/ScheduleTreeTransform.cpp

## Purpose

`ScheduleTreeTransform.cpp` provides reusable schedule-tree rewriting utilities for Polly. It contains generic bottom-up schedule reconstruction, extension-node hoisting, loop unroll and fission transforms, tiling helpers, register tiling, greedy loop fusion, and utilities for loop metadata marks and AST build options.

## Important APIs and Data Structures

- `ScheduleTreeRewriter`: CRTP visitor that rebuilds schedule trees while allowing derived classes to override specific node types.
- `ExtensionNodeRewriter`, `CollectASTBuildOptions`, `ApplyASTBuildOptions`: machinery used by `hoistExtensionNodes`.
- `BandCollapseRewriter`: collapses perfectly nested non-permutable bands.
- `GreedyFusionRewriter`: top-down loop fusion rewriter that tracks unresolved validity dependences.
- Exported functions include `isBandMark`, `getBandAttr`, `hoistExtensionNodes`, `applyFullUnroll`, `applyPartialUnroll`, `getPartialTilePrefixes`, `getIsolateOptions`, `getDimOptions`, `tileNode`, `applyRegisterTiling`, `applyMaxFission`, and `applyGreedyFusion`.
- `BandAttr` metadata is carried through ISL mark ids and used to preserve loop metadata around transformations.

## Control Flow

Most transforms rebuild a subtree into a fresh `isl::schedule`. `rebuildBand` copies selected band members, permutability, coincidence, and AST loop attributes. The generic rewriter handles domains, bands, sequences, sets, leaves, marks, extensions, and filters.

`hoistExtensionNodes` first checks if a schedule contains extension nodes. If so, it collects existing AST build options, rewrites the tree so extension domains are integrated into surrounding bands and domains, and reapplies AST build options afterward because anchored schedule nodes cannot be rewritten safely.

Unroll helpers remove loop marks, inspect a single-member band, and replace it with sequence filters for full or partial unrolling. Partial unrolling reconstructs a strided loop and optionally attaches follow-up loop metadata from the original mark. `applyMaxFission` replaces a loop body with a sequence of filters for each fissionable statement or subloop.

Tiling helpers call ISL band tiling, insert mark nodes for tile and point loops, and optionally attach unroll AST options for register tiling. Greedy fusion collects candidate bands in sequence-like regions, checks whether fusing outer loops preserves validity dependences, reconstructs fused bodies, recurses into newly fused loops, and collapses bands introduced by loop-by-loop fusion.

## Dependencies

The file depends on `ScheduleTreeTransform.h`, ISL schedule APIs, Polly ISL support helpers, `ScopHelper` loop-attribute helpers, LLVM metadata APIs, and LLVM unroll metadata constants. It is a dependency of the schedule optimizer and matrix multiply optimizer for tiling, isolation, extension hoisting, and fusion.

## Integration Points

`ScheduleOptimizer.cpp` uses `tileNode`, `applyRegisterTiling`, `getPartialTilePrefixes`, `getIsolateOptions`, `getDimOptions`, `applyGreedyFusion`, and `hoistExtensionNodes`. `MatmulOptimizer.cpp` uses tile/isolate/dim-option helpers to build matrix-multiply micro-kernel schedules and to manage extension nodes introduced for packing.

The loop mark helpers integrate schedule-tree transformations with LLVM loop metadata so follow-up metadata can survive unroll-like transformations.

## Risks

Schedule tree rewrites must preserve execution order, filter domains, band attributes, and metadata. Extension-node hoisting is especially delicate because AST build options can anchor schedule nodes; the file avoids this by deferring option reapplication.

Greedy fusion is conservative but still depends on correct validity dependence modeling. It only fuses bands, and it may split multi-member bands before later collapsing them, which can affect metadata and permutability if not preserved carefully. Partial unrolling assumes schedule stride and origin properties that are noted as not universally true.

## Test and Build Signals

Tests should validate extension-node hoisting, full and partial unroll output, metadata propagation, tiling marks, register-tiling unroll options, max fission, and greedy fusion preserving dependence order. Debug output under `polly-opt-isl` helps trace fusion and band collapse. Build coverage requires ISL schedule tree APIs and LLVM metadata/unroll headers.
