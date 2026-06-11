# Research: sources/mold/third-party/tbb/src/tbb/tcm.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/tcm.h`
- Purpose: C ABI declaration for TCM permit-management integration.
- Important symbols/config: result codes, permit states/flags, CPU constraints, priority constants, request/permit structs and initializers, callback signature `tcm_callback_t`, opaque `tcm_permit_handle_t`, and exported APIs like `tcmConnect`, `tcmRequestPermit`, `tcmRegisterThread`, `tcmGetVersionInfo`.
- Dependencies/integration/risk: used by `tcm_adaptor.cpp` through dynamic linking. This is binary-interface surface, so struct layout and constants are ABI-sensitive. Study note: permits can carry concurrency arrays and CPU masks, but this subset only shows shape, not implementation.
