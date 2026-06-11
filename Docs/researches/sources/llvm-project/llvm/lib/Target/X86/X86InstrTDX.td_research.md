# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrTDX.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrTDX.td`
- Purpose: defines Intel TDX instruction encodings.
- Important symbols/config: 64-bit-only `SEAMCALL`, `SEAMRET`, `SEAMOPS` are gated by `Predicates = [In64BitMode]`; common `TDCALL` is always declared under `WriteSystem`.
- Dependencies: minimal; uses generic `I`, `TB`, `PD`, `MRM_*` encoding selectors, and scheduling class `WriteSystem`.
- Integration role: supplies MC/backend knowledge for TDX instructions without attaching SelectionDAG semantics. This mirrors the style used for other privileged ISA extension files.
- Risks: empty semantic patterns mean no direct codegen lowering path is declared here. Any frontend/builtin support would need separate wiring. Because the file is small, missing feature predicates would be especially easy to overlook.
- Study notes: compare with `X86InstrSVM.td` and `X86InstrVMX.td`; TDX is modeled as a thin declarative layer over common X86 instruction infrastructure.
