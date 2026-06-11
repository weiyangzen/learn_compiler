# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCSubtarget.h

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSubtarget.h`
- Purpose: declares the PPC subtarget state object and the backend-facing API for CPU features, ABI details, scheduling behavior, and GlobalISel services.
- Important symbols/config: stores generated feature booleans, `InstrItins`, `StackAlignment`, ABI/endian state, `HasPOPCNTD`, and owned helpers (`FrameLowering`, `InstrInfo`, `TLInfo`, DAG/GlobalISel info); exposes helpers for descriptor/TOC/thread pointer registers and per-ABI properties.
- Dependencies/integration: inherits `PPCGenSubtargetInfo`; used throughout PPC codegen to query instruction selection, calling convention, register allocation order, and scheduling policy.
- Risks/study notes: many convenience predicates encode ABI assumptions (`usesFunctionDescriptors`, TOC/thread-pointer registers); callers should prefer these helpers over open-coding ABI logic to avoid ELFv1/ELFv2/AIX divergence bugs.
