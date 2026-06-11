# Research: sources/llvm-project/llvm/lib/Target/Mips/TargetInfo/MipsTargetInfo.cpp

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/TargetInfo/MipsTargetInfo.cpp`
- Purpose: defines the four `Target` singletons and registers them with LLVM target registry.
- Important symbols/config: `getTheMipsTarget`, `getTheMipselTarget`, `getTheMips64Target`, `getTheMips64elTarget`; `LLVMInitializeMipsTargetInfo()` registers triples `mips`, `mipsel`, `mips64`, `mips64el` with `HasJIT=true`.
- Dependencies/integration: foundational entry point used before MC/codegen registration.
- Risks/study notes: minimal file, but it establishes user-facing target names and endian/bitness mapping.
