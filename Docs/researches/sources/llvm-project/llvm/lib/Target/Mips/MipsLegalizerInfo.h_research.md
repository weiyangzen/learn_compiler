# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsLegalizerInfo.h

Source group: `group-006537-e52be03ebd13`
Grouped report: `Docs/researches/groups/group-006537-e52be03ebd13_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsLegalizerInfo.h`
- Purpose: Declaration for the Mips GlobalISel legalizer implementation.
- Important symbols:
  - `class MipsLegalizerInfo : public LegalizerInfo`
  - Constructor `MipsLegalizerInfo(const MipsSubtarget &ST)`
  - Overrides `legalizeCustom` and `legalizeIntrinsic`
- Dependencies/integration:
  - Includes GlobalISel observer and `LegalizerInfo` headers.
  - Forward-declares `MipsSubtarget`; implementation details live in the `.cpp`.
- Integration role:
  - This is the target-specific legalizer entry point wired into the Mips backend.
- Risks:
  - Header guard name (`MIPSMACHINELEGALIZER_H`) does not match the filename exactly, but it is internally consistent in this file.
- Study notes:
  - Minimal interface: almost all behavior is data-driven or implemented in the `.cpp`.
