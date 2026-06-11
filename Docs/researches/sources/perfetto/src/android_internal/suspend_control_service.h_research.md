# Research: sources/perfetto/src/android_internal/suspend_control_service.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/suspend_control_service.h`
Exports `KernelWakelock` and `GetKernelWakelocks`. Purpose is a plain-C ABI for suspend stats without Android headers. Study note: struct stores `bool is_kernel`, so ABI layout assumptions matter across toolchains.
