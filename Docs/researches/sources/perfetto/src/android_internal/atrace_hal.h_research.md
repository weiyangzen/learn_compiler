# Research: sources/perfetto/src/android_internal/atrace_hal.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/atrace_hal.h`
Declares the stable C-facing shim for atrace HAL access without exposing Android or Perfetto headers. Main ABI is `TracingVendorCategory` plus exported `ListCategories`, `EnableCategories`, `DisableAllCategories`, and `ForgetService`, all with default visibility and `extern "C"`. Integration role: this is what non-platform code can dlsym/load. Risk: fixed buffer sizes constrain category names/descriptions.
