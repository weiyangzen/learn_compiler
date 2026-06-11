# Research: sources/perfetto/src/android_internal/atrace_hal.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/atrace_hal.cc`
Implements C ABI wrappers over `android.hardware.atrace@1.0::IAtraceDevice`. Key symbols are process-global `g_atraceHal`, lazy `GetService()`, and exported `ListCategories`, `EnableCategories`, `DisableAllCategories`, `ForgetService`. It copies HAL category data into fixed-size C structs with `strlcpy` and never checks return status for enable/disable calls. Risk: global cached service is not thread-safe and status failures are silently ignored.
