# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-cmpxchg.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-cmpxchg.s`
Purpose is to check the heavy locked/unlocked 64-bit compare-and-exchange memory forms `cmpxchg8b` and `cmpxchg16b`. The key symbols are the four mnemonics and their very large checked uOp counts, latencies, and broad port pressure footprints, with both `MayLoad` and `MayStore` set. Integration-wise this validates complex read-modify-write instruction modeling, including locked encodings. Risk is that these numbers are coarse and sensitive to how LLVM models serialization/atomicity; failures may indicate either true scheduler changes or refined abstraction choices.
