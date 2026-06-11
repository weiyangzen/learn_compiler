# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ShuffleDecode.h

Source group: `group-006613-8a1dfdfa3855`
Grouped report: `Docs/researches/groups/group-006613-8a1dfdfa3855_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ShuffleDecode.h`
- Purpose: public declaration surface for the X86 shuffle-decoding helpers and sentinel values.
- Important symbols: `SM_SentinelUndef = -1`, `SM_SentinelZero = -2`; function declarations cover fixed-immediate, variable-mask, broadcast, extend, and scalar-move cases.
- Dependencies/config: forward-declares `APInt`, `ArrayRef`, and `SmallVectorImpl` to keep includes light; only `<cstdint>` is included directly.
- Integration role: shared interface for backend code needing to interpret X86 vector shuffle instructions as LLVM masks without depending on the `.cpp` implementation details.
- Risks/study notes: the header documents intent briefly, but contract details are implicit: masks are appended, not cleared; some functions model two-source shuffles by indexing above `NumElts`; callers need to know those conventions.
