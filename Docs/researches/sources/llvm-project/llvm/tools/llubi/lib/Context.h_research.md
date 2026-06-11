# Research: sources/llvm-project/llvm/tools/llubi/lib/Context.h

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/llubi/lib/Context.h`
Declares the interpreter’s semantic model: memory/object lifetime enums, nondeterminism and NaN-behavior policies, `ProgramExitInfo`, `MemoryObject`, `EventHandler`, endian-aware `BytesView`, and the central `Context` API. Key configuration knobs are memory limit, `VScale`, max steps/stack depth, determinism, undef/NaN behavior, and fused-multiply-add policy; dependencies include LLVM `DataLayout`, `Module`, FP env, and `TargetLibraryInfo`. Integration role is the contract consumed by the executor and libcall layer; study note: comments document the intended UB model clearly, especially Alive/Dead/Freed transitions and scalable-type sizing rules.
