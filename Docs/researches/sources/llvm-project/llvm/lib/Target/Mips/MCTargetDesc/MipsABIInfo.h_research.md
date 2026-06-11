# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIInfo.h

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIInfo.h`
- Declares the lightweight `MipsABIInfo` value type and its public query surface.
- Core symbol is `enum class ABI { Unknown, O32, N32, N64 }`, with constructors/factories plus predicates `IsO32/IsN32/IsN64`.
- Integration role: this header is the stable ABI decision API consumed by asm info, backend creation, stack/register selection, and calling convention support.
- Risk/study note: ordering operator is relied on by generated subtarget logic to resolve conflicting ABI options, so enum ordering is semantically significant.
