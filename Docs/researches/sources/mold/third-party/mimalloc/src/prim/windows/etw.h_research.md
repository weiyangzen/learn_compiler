# Research: sources/mold/third-party/mimalloc/src/prim/windows/etw.h

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/prim/windows/etw.h`
Purpose: generated Event Tracing for Windows header for the `microsoft-windows-mimalloc` provider.

- The file is mostly Message Compiler boilerplate that abstracts ETW registration, enablement checks, provider traits, and event write macros across user-mode and kernel-mode builds.
- Provider GUID is `138f4dbb-ee04-4899-aa0a-572ad4475779`; two event descriptors are declared: `ETW_MI_ALLOC` and `ETW_MI_FREE`.
- Core generated infrastructure includes `MCGEN_TRACE_CONTEXT`, `McGenControlCallbackV2`, `McGenEventRegister`, `McGenEventUnregister`, `McGenEventWrite`, and enablement-bit handling macros.
- The actual mimalloc-facing surface is `EventRegistermicrosoft_windows_mimalloc`, `EventUnregistermicrosoft_windows_mimalloc`, `EventWriteETW_MI_ALLOC(Address, Size)`, and `EventWriteETW_MI_FREE(Address, Size)`.
- `MCGEN_*` override macros allow integrators to substitute alternate ETW APIs, but must remain simple identifiers; the header intentionally emits compile-time validation errors for bad overrides.
- Integration role: Windows-specific telemetry ABI/header, likely included by another source that emits allocation/free events.
- Risk: this is generated code with many ABI/toolchain assumptions (`__declspec`, ETW SDK types, warning pragmas); it is not portable beyond Windows.
- Study note: no allocator logic lives here, but it is relevant for binary/tooling behavior because it fixes provider IDs, event IDs, and payload shapes.
