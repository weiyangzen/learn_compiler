# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/decp.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decp.s`
Positive test for `decp` on scalar and vector destinations, with canonicalization from bare `p15` to `p15.{h,s,d}` for vector destinations and an allowed unpredicated MOVPRFX sequence. Integration role: protects typed-predicate printing and mixed scalar/vector decrement-by-predicate encodings.
