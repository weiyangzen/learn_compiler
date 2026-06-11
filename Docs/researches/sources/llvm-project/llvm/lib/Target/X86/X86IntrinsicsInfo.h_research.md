# Research: sources/llvm-project/llvm/lib/Target/X86/X86IntrinsicsInfo.h

Source group: `group-006626-3189ce9d0005`
Grouped report: `Docs/researches/groups/group-006626-3189ce9d0005_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86IntrinsicsInfo.h`

- Purpose: central lookup table for X86 intrinsic lowering metadata. It classifies each `llvm.x86.*` intrinsic into a lowering pattern and associates one or two opcodes/ISD nodes used later by X86 SelectionDAG lowering.
- Important symbols: `IntrinsicType` is the pattern enum; `IntrinsicData` stores `{Id, Type, Opc0, Opc1}`; `X86_INTRINSIC_DATA` builds entries from `Intrinsic::x86_*`. `IntrinsicsWithChain` covers side-effecting / chain-sensitive intrinsics, while `IntrinsicsWithoutChain` covers ordinary value-producing intrinsics.
- Dependencies: `X86ISelLowering.h` provides `X86ISD::*` nodes, `X86InstrInfo.h` provides concrete opcodes like `X86::RDTSC`, and `llvm/IR/IntrinsicsX86.h` provides intrinsic IDs.
- Integration role: `getIntrinsicWithChain()` and `getIntrinsicWithoutChain()` do `lower_bound` lookups, so later lowering code can dispatch by table instead of large switch trees. `verifyIntrinsicTables()` is a debug-time integrity check for sorting and uniqueness.
- Risks: the tables are manually maintained and must stay sorted by intrinsic ID. A missing sort, duplicate, or wrong `IntrinsicType` silently misroutes lowering in release builds and only trips `assert`s in debug builds. `Opc0/Opc1` meaning is type-dependent, so entry mistakes are easy to make.
- Study notes: the file mixes several generations of ISA support in one registry: MMX/SSE/AVX/AVX512/AVX10/AMX-adjacent conversions, mask/round/SAE variants, and special cases like `INTR_TYPE_CAST_MMX`. The dominant pattern is “table-driven lowering policy,” not instruction semantics.
