# Research: sources/llvm-project/llvm/lib/Target/X86/X86Schedule.td

Source group: `group-006632-a467f4c809e7`
Grouped report: `Docs/researches/groups/group-006632-a467f4c809e7_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86Schedule.td`
Purpose: shared X86 scheduling vocabulary and helper infrastructure. This file does not model any concrete CPU; it defines the abstract `SchedRead`/`SchedWrite` symbols, wrapper classes, folded-load conventions, vector-width families, and generic fallback models that target-specific files instantiate.

Important symbols/configuration:
- Read markers:
  - `ReadAfterLd`, `ReadAfterVecLd`, `ReadAfterVecXLd`, `ReadAfterVecYLd` mark operands whose true readiness is delayed by folded loads.
  - `ReadInt2Fpu` marks integer-to-vector bypass behavior.
- Write helpers:
  - `WriteRMW` represents the store part of folded read-modify-write operations.
  - `multiclass X86WriteRes` is the generic helper for emitting a `WriteRes` with ports/latency/uops.
  - `class X86FoldableSchedWrite` and `multiclass X86SchedWritePair` define the paired register/folded-load scheduling scheme used across the backend.
  - `X86WriteResUnsupported` and `X86WriteResPairUnsupported` let per-CPU models explicitly mark unsupported forms.
- Structural wrappers:
  - `X86SchedWriteWidths`, `X86SchedWriteSizes` group scalar/XMM/YMM/ZMM or PH/PS/PD variants.
  - `X86SchedWriteMoveLS*` and `X86SchedWriteMaskMove*` bundle move/load/store and masked load/store families.
- The bulk of the file declares abstract scheduling names: `WriteALU`, `WriteIMul*`, `WriteFAdd*`, `WriteVecALU*`, `WriteCvt*`, `WriteAES*`, `WriteFence`, `WriteSystem`, `WriteMicrocoded`, etc.
- Wrapper definitions near the end, such as `SchedWriteFAdd`, `SchedWriteVecALU`, `SchedWriteCvtPS2DQ`, convert the raw `Write*` symbols into width/size-indexable bundles that other instruction definitions can consume.
- Generic fallback models:
  - `GenericX86Model` sets `IssueWidth = 4`, `MicroOpBufferSize = 32`, `LoadLatency = 4`, `HighLatency = 10`, `PostRAScheduler = 0`, `CompleteModel = 0`.
  - `GenericModel` and `GenericPostRAModel` instantiate that baseline.

Dependencies:
- This file depends only on TableGen scheduling primitives and the existence of downstream X86 instruction definitions that will reference these abstract names.
- The processor-specific files depend directly on this file; it is the shared contract they fill in.

Integration role:
- It is the central ABI between X86 instruction descriptions and concrete CPU schedule models.
- Per-CPU files such as the Skylake client/server models consume these abstract `Write*` families and assign real resources.
- Instruction definitions can stay relatively architecture-generic by referring to wrappers like `SchedWriteFAdd` or `SchedWriteVecMoveLS` rather than hardcoding per-core details.

Risks:
- Several abstractions deliberately collapse distinctions: many ZMM forms reuse `ReadAfterVecYLd`, and some ZMM move/store wrappers reuse YMM load/store writes, so width-specific behavior is partly approximated.
- Comments explicitly note known simplifications, e.g. `HighLatency=10` is optimistic and PH currently reuses PS scheduling.
- Because the file is a shared contract, changing a `Write*` declaration or wrapper can ripple widely across CPU models and instruction patterns.

Study notes:
- Read this file before any per-CPU schedule file; it defines the naming system those files implement.
- The most important concept is the folded-load pair: `NAME` plus `NAMELd`, carried by `X86FoldableSchedWrite`.
- The width/size wrapper classes are what make later files readable; they reduce repeated instruction scheduling logic across scalar/XMM/YMM/ZMM and PH/PS/PD dimensions.
- `GenericX86Model` is a fallback, not a performance-tuned target model.
