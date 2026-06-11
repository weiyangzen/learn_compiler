# Research: sources/mold/third-party/tbb/test/tbb/test_tbb_header.cpp

Source group: `group-007422-53c47d236e5c`
Grouped report: `Docs/researches/groups/group-007422-53c47d236e5c_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_tbb_header.cpp`
- Purpose: header/export smoke test ensuring `tbb/tbb.h` exposes the full public API surface and links correctly, including exception classes and debug-mode configuration handling.
- Important symbols/config: macro-based compile/link probes `TestTypeDefinitionPresence*` and `TestFuncDefinitionPresence`; `DefinitionPresence()` enumerates a broad symbol matrix across containers, flow graph, algorithms, synchronization, arenas, info APIs, and preview types. `_DEBUG`, `TBB_USE_DEBUG`, `__TBB_TEST_SECONDARY`, `__TBB_CPF_BUILD`, and `__TBB_NO_IMPLICIT_LINKAGE` are central.
- Dependencies: `common/config.h`, `_config.h`, `tbb/tbb.h`, doctest in the primary build, plus standard exception types.
- Integration role: acts as an umbrella API/ABI presence check for packaging and exported symbol completeness; it is especially relevant to downstream consumers that rely on “include one header, link one library” behavior.
- Risks: it tests presence, not semantics; failures often indicate packaging/config/export issues rather than algorithmic bugs. Debug-macro logic is compiler-specific and intentionally mutates `_DEBUG`, which can expose fragile config assumptions.
- Study notes: `TestExceptionClassesExports()` is the linker/export-sensitive part; `Secondary()` exists solely to support the multi-translation-unit duplicate-definition test paired with the secondary file.
