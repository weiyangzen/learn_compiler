# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/SignatureParts.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/SignatureParts.yaml`
Purpose: validate standalone DXContainer signature parts `ISG1`, `OSG1`, and `PSG1`. Important symbols are signature parameter fields such as `SystemValue`, `CompType`, `Mask`, `ExclusiveMask`, and tessellation-specific semantics like `FinalQuadEdgeTessfactor` and `FinalQuadInsideTessfactor`; integration role is verifying that per-part signature payloads are preserved independently of PSV metadata. Risk: semantic-name to enum mapping and register/mask packing are the fragile points.
