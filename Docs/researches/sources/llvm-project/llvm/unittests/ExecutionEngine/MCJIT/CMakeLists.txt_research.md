# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/CMakeLists.txt

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/CMakeLists.txt`
- **Purpose:** Declares the `MCJITTests` target and its platform-specific source/configuration.
- **Important symbols/configuration:** Links analysis/core/execution-engine/MC/MCJIT/passes/runtime dyld/scalar opts/support/target/native codegen pieces; source list includes core, C API, memory manager, multiple module, and object cache tests; appends `MCJITTests.def` on MSVC; exports all symbols under MinGW/Cygwin via linker flags.
- **Dependencies:** Full MCJIT stack plus target support.
- **Integration role:** Build manifest for native-codegen MCJIT tests.
- **Risks:** Platform-conditional source and link flags mean behavior differs by toolchain.
- **Study notes:** Shows how LLVM keeps MCJIT tests portable across Windows variants.
