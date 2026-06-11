# Research: sources/mold/third-party/tbb/src/tbb/tools_api/legacy/ittnotify.h

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbb/tools_api/legacy/ittnotify.h`
Legacy public ITT API header. It provides platform/calling-convention setup, versioned function-pointer naming macros, and macro-based user-facing APIs for control, thread naming, sync events, events, memory access, state, and frame instrumentation.

- Important symbols/configuration: platform detection (`ITT_OS*`, `ITT_PLATFORM*`), calling conventions (`ITTAPI`, `LIBITTAPI`), versioning macros (`ITT_VERSIONIZE`, `ITTNOTIFY_NAME`), and convenience call wrappers like `ITTNOTIFY_VOID` / `ITTNOTIFY_DATA`; `INTEL_NO_MACRO_BODY` and `INTEL_NO_ITTNOTIFY_API` can suppress macro bodies.
- Dependencies: uses `ITT_STUB/ITT_STUBV` to declare extern function pointers; interlocks with the static loader implementation that fills those pointers.
- Integration role: this is the compatibility surface older code compiles against. Call sites typically expand to indirect calls through versioned pointer variables populated by `ittnotify_static.c` or a dynamic collector.
- Risks: macro-heavy API can obscure whether a call is direct, indirect, or compiled out; behavior differs by UNICODE/Windows mode; versioned symbol-name construction must exactly match loader expectations.
- Study notes: the top half is infrastructure, the lower blocks are API families. The actual runtime behavior only becomes clear when paired with `ittnotify_static.c`.
