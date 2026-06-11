# Research: sources/llvm-project/llvm/lib/Transforms/IPO/ExpandVariadics.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/ExpandVariadics.cpp`
- Purpose: rewrites variadic functions/calls into fixed-arity `va_list` forms, either as an optimization preserving ABI or as ABI-lowering for supported targets.
- Important symbols/configuration: hidden override `expand-variadics-override` with `Unspecified/Disable/Optimize/Lowering`; core abstractions are `VariadicABIInfo`, `ExpandVariadics`, and `ExpandedCallFrame`; target implementations shown for AMDGPU, NVPTX, SPIR-V, and Wasm.
- Dependencies/integration: heavily uses `IRBuilder`, `Intrinsic::{vastart,vaend,vacopy}`, `DataLayout`, `ModuleUtils` lifetime intrinsics, target triples, and target-specific address spaces (`NVPTXAS`, SPIR-V generic AS handling). It rewrites both function definitions and callsites, then cleans up remaining va intrinsics.
- Risks/study notes: legality is narrow: only certain calling conventions, no naked functions, no musttail expansion, no invoke-site support in initial implementation, and ABI rewrite can fatal on unsupported `CallBase` shapes. The pass is deeply ABI-sensitive: frame layout, indirect/byval/byref handling, stack alignment, and target-specific `va_list` representation are the critical study areas.
