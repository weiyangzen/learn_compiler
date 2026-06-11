# Research: sources/mold/third-party/tbb/src/tbbmalloc_proxy/function_replacement.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc_proxy/function_replacement.h`
Purpose: declarations and constants for Windows function replacement. Important symbols: `FRR_TYPE`, `FRR_ON_ERROR`, `ReplaceFunctionA/W`, `IsPrologueKnown`, `Int2Ptr`, and trampoline constants like `MAX_PROBE_SIZE`, `SIZE_OF_RELJUMP`, `SIZE_OF_INDJUMP`, `MAX_DISTANCE`, `MAX_NUM_BUFFERS`. Dependencies: this header assumes Windows types such as `HMODULE`, `LPVOID`, and `UINT_PTR` are already visible from includers. Integration role: shared contract between the proxy’s replacement logic and the Windows-specific replacement driver in `proxy.cpp`. Risks/study notes: header is not standalone; constants encode x86/x64 patching assumptions and must match implementation exactly.
