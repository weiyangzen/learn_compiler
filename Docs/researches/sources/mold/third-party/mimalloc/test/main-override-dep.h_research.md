# Research: sources/mold/third-party/mimalloc/test/main-override-dep.h

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/main-override-dep.h`
Purpose: exports the DLL test surface used by the override tests.

Important symbols/configuration: defines `TestAllocInDll` with `__declspec(dllexport) std::string GetString();`, so this header is Windows-specific in its current form.

Dependencies/integration: consumed by the corresponding `.cpp` and by the external test project mentioned in comments.

Risks/study notes: no non-Windows export macro abstraction is present here; portability is intentionally limited to the DLL test case.
