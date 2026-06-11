# Research: sources/llvm-project/llvm/unittests/CAS/CMakeLists.txt

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CAS/CMakeLists.txt`
- Purpose: configures the `CASTests` target and optional on-disk CAS source set.
- Important symbols/configuration: `ONDISK_CAS_TEST_SOURCES`, `LLVM_OPTIONAL_SOURCES`, conditional `unset(...)` when `LLVM_ENABLE_ONDISK_CAS` is off, `LLVM_LINK_COMPONENTS` = `Support`, `CAS`, `TestingSupport`.
- Dependencies: parent unittest macros and `LLVMTestingSupport`.
- Integration role: compile-time feature gating for the large on-disk CAS test surface.
- Risks: optional sources disappear entirely when on-disk CAS is disabled, so missing runtime coverage is configuration-driven, not necessarily a regression.
- Study notes: `OnDiskCommonUtils.cpp` is built unconditionally because even non-optional tests include it.
