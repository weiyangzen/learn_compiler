# Research: sources/llvm-project/llvm/lib/Target/X86/GISel/X86LegalizerInfo.cpp

Source group: `group-006610-055497c4d081`
Grouped report: `Docs/researches/groups/group-006610-055497c4d081_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86LegalizerInfo.cpp`
Purpose: x86 GlobalISel legality specification plus custom legalization routines. It defines which generic operations/types are legal, need widening/clamping/scalarization, lower to libcalls, or require custom rewriting.

Important symbols/configuration:
- The constructor derives feature flags (`HasSSE*`, `HasAVX*`, `UseX87`, `HasBMI`, etc.) and builds legality tables with `getActionDefinitionsBuilder`.
- LLT aliases (`s8`, `s32`, `v4s32`, `p0`, etc.) drive the legality matrix.
- Custom legalizers implemented here include:
  - `legalizeBuildVector`
  - `legalizeSITOFP` / `legalizeFPTOSI`
  - `legalizeFPTOUI` / `legalizeUITOFP`
  - `legalizeNarrowingStore`
  - `legalizeGETROUNDING` / `legalizeSETROUNDING`
  - `legalizeGLOBAL_VALUE`

Dependencies:
- GlobalISel legality DSL and helper APIs.
- x86 subtarget/target-machine feature queries.
- Machine constant pool, frame info, and x86 SSE intrinsics for MXCSR access.

Integration role:
- This is the type/op legality gate before selection. It determines whether later selector code sees an operation directly, after type transformation, after lowering, or after custom rewriting.

Risks and sharp edges:
- The legality matrix is dense and highly feature-dependent; selector and legalizer support must stay synchronized.
- Several operations are only custom-legalized for narrow cases and otherwise return `false`.
- Rounding-mode legalization uses stack temporaries plus x87 control word / MXCSR bit manipulations with magic constants, so correctness depends on exact bit conventions.

Study notes:
- Read by opcode family, not top-to-bottom.
- The most valuable cross-check is between custom legalization here and custom selection in `X86InstructionSelector.cpp`; unsupported gaps usually show up where one side assumes the other has normalized the MIR first.
