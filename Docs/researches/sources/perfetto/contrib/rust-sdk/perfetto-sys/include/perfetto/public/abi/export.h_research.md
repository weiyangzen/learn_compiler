# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/export.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/export.h`
Visibility/export macro header for the public ABI. `PERFETTO_SDK_EXPORT` resolves to DLL import/export attributes unless disabled for static linking, keyed off `PERFETTO_SHLIB_SDK_IMPLEMENTATION` and `PERFETTO_SDK_DISABLE_SHLIB_EXPORT`. ABI relevance is high on Windows/shared-library builds.
