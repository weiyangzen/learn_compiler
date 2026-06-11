# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-hull.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-hull.yaml`
Purpose: PSV v0 hull-shader coverage. Important fields are `InputControlPointCount`, `OutputControlPointCount`, `TessellatorDomain`, and `TessellatorOutputPrimitive`, all set to large explicit values and round-tripped through ObjectYAML. Study note: this file isolates stage-specific hull metadata before later PSV versions add ViewID/signature data.
