# Research: sources/llvm-project/polly/include/polly/ScopGraphPrinter.h

## Purpose

`ScopGraphPrinter.h` declares graph-view and graph-print support for SCoP detection results. It adapts Polly's `ScopDetection` to LLVM graph traits so detected SCoPs can be viewed or emitted as DOT graphs.

## Important APIs and Data Structures

- `llvm::GraphTraits<polly::ScopDetection *>` maps detection to the underlying `RegionInfo` graph traversal.
- `llvm::DOTGraphTraits<polly::ScopDetection *>` customizes graph name, edge attributes, node labels, string escaping, region clusters, and graph features.
- `polly::ViewFilter` and `polly::ViewAll` are external graph-display options.
- `ScopViewer`, `ScopOnlyViewer`, `ScopPrinter`, and `ScopOnlyPrinter` are DOT viewer/printer pass wrappers over `ScopAnalysis`.

## Control Flow

Graph traits expose the detection's region tree to LLVM's DOT infrastructure. Viewer/printer passes process a function, obtain `ScopAnalysis`, and either display or print the graph, optionally filtering by SCoP or view settings.

## Dependencies

The header includes `ScopDetection.h`, LLVM DOT graph traits/printers/viewers, region info, raw streams, and graph writer support through included LLVM headers.

## Integration Points

The phase manager has `DotScops`, `DotScopsOnly`, `ViewScops`, and `ViewScopsOnly` phases. These passes provide debugging and visualization for detection output before SCoP construction.

## Risks

Graph output must not mutate analysis state. Filtering logic can hide relevant regions and confuse debugging if options are inconsistent. DOT labels must escape IR strings correctly to avoid invalid graph output.

## Test and Build Signals

Tests can run graph printer passes and match DOT structure, labels, and filtering behavior. Viewer passes are harder to test automatically but should build cleanly. API drift in LLVM graph traits or region graph traversal is the main build risk.
