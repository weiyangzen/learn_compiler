# Research: sources/llvm-project/llvm/unittests/CAS/CASTestConfig.cpp

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CAS/CASTestConfig.cpp`
- Purpose: provides CAS test backend instantiation and custom-hasher utilities.
- Important symbols: `CustomHasherOnDiskCASTest::{store,digest}`, `createInMemory`, `createOnDisk`, and `INSTANTIATE_TEST_SUITE_P(...)` calls for in-memory, on-disk, builtin, and SHA1 variants.
- Dependencies: `OnDiskCommonUtils`, `ObjectStore`, `ActionCache`, `SHA1`, `BuiltinObjectHasher`.
- Integration role: centralizes backend matrix setup so individual CAS tests stay backend-agnostic.
- Risks: on-disk coverage is compiled out under `!LLVM_ENABLE_ONDISK_CAS`; test breadth therefore depends on build configuration.
- Study notes: `setMaxOnDiskCASMappingSize()` uses `std::call_once`, making the reduced test mapping size a global shared knob.
