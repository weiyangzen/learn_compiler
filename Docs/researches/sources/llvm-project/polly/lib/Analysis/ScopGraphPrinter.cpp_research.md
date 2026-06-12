# Research: sources/llvm-project/polly/lib/Analysis/ScopGraphPrinter.cpp

## Purpose

`ScopGraphPrinter.cpp` customizes DOT graph output for SCoP detection. It prints the function/region control-flow graph with nested region clusters, highlights maximal valid SCoP regions, annotates invalid regions with rejection messages, and filters which functions should be shown.

This file is visualization support rather than core detection or construction logic.

## Important APIs and Data Structures

- Global `polly::ViewFilter` and `polly::ViewAll` are command-line controlled by `-polly-view-only` and `-polly-view-all`.
- `DOTGraphTraits<ScopDetection *>::getEdgeAttributes(...)` suppresses layout constraints on backedges entering enclosing region headers, improving DOT layout.
- `DOTGraphTraits<ScopDetection *>::escapeString(StringRef)` escapes double quotes for DOT labels.
- `DOTGraphTraits<ScopDetection *>::printRegionCluster(ScopDetection *SD, const Region *R, raw_ostream &O, unsigned depth)` recursively emits `subgraph cluster_*` blocks for regions.
- `DOTGraphTraits<ScopDetection *>::addCustomGraphFeatures(...)` sets the DOT colorscheme and starts cluster printing at the top-level region.
- `ScopViewer::processFunction(Function &F, const ScopDetection &SD)` decides whether a function should be viewed.

The primary data consumed is `ScopDetection`, `RegionInfo`, `Region`, `RegionNode`, `BasicBlock`, and debug-location metadata via `getDebugLocation`.

## Control Flow

DOT rendering asks graph traits for edge attributes and custom graph features. For each edge, `getEdgeAttributes` ignores subregion edges, then checks whether the destination block is the entry of a containing region and the source block is inside that region. Such backedges receive `constraint=false`, so DOT does not use them to determine node rank.

`addCustomGraphFeatures` writes the `paired12` colorscheme and invokes `printRegionCluster` for the top-level region. `printRegionCluster` emits a nested cluster, computes optional `file:line-line` location text, appends the first invalid-region message from `ScopDetection::regionIsInvalidBecause`, and styles the cluster. Maximal SCoP regions are filled green (`color = 3`); other regions use solid colored outlines based on region depth while avoiding green. It then recurses into subregions and emits graph nodes for basic blocks that belong directly to the current region.

`ScopViewer::processFunction` applies the user filter. A function is skipped if `ViewFilter` is non-empty and its name does not contain the filter substring. If `ViewAll` is set, accepted-by-name functions are shown even with no SCoPs. Otherwise, only functions with at least one detected SCoP are shown.

## Dependencies

This file depends on `polly/ScopGraphPrinter.h` for graph/viewer declarations and on `polly/ScopDetection.h` for valid-region and rejection queries. It uses LLVM's `DOTGraphTraits`, `GraphTraits<RegionInfo *>`, `GraphWriter`, command-line option support, raw streams, `RegionInfo`, `Region`, and basic block graph access.

It also depends on debug-location utilities declared in Polly support headers included transitively by the graph-printer header or detection header.

## Integration Points

- Consumes `ScopDetection::getRI`, `ScopDetection::isMaxRegionInScop`, `ScopDetection::regionIsInvalidBecause`, and SCoP iteration through `SD.begin()`/`SD.end()`.
- Integrates with LLVM graph writing/viewing infrastructure through the `DOTGraphTraits<ScopDetection *>` specialization.
- Uses rejection messages ultimately produced by `ScopDetectionDiagnostic.cpp` to annotate invalid cluster labels.
- Controlled by Polly visualization options `-polly-view-only` and `-polly-view-all`.

## Risks

- DOT labels include raw invalid-region messages after quote escaping only. Other DOT-sensitive characters or long IR-derived messages can still make graphs hard to read.
- Cluster IDs use pointer values. They are unique within a run but unstable across runs, which is fine for DOT generation but unsuitable for golden tests that compare full DOT text.
- The backedge heuristic walks parent regions from the destination block; subtle `RegionInfo` changes can alter layout attributes without changing detection behavior.
- `processFunction` uses substring matching, not regex matching, for `ViewFilter`, unlike some detection filters.
- The color choice is depth-derived and only avoids green for non-SCoPs. Deep region nesting may reuse colors and reduce readability.

## Test and Build Signals

- Visualization tests should check that valid maximal SCoPs are emitted as filled green clusters and invalid regions include their first rejection message in the label.
- Tests for `-polly-view-only` should use function names where substring behavior is unambiguous.
- Tests for `-polly-view-all` should cover functions with and without detected SCoPs.
- DOT output tests should avoid matching pointer-based cluster IDs exactly.
- Build sensitivity is mostly around LLVM graph writer/DOT traits APIs and Polly `ScopDetection` query signatures.
