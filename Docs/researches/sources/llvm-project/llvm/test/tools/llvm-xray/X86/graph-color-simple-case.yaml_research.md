# Research: sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-color-simple-case.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-color-simple-case.yaml`
Purpose: tests graph DOT output with metric-based coloring on edges and vertices. Important config is a root calling many leaf ids with steadily increasing durations; `-e sum -c sum` colors edges and `-v sum -b sum` colors record-shaped vertex labels. Dependencies are graph generation, metric normalization, and color mapping. Integration role is visualization-output coverage; risk is high brittleness because exact color hex values are asserted.
