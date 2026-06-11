# Research: sources/perfetto/src/android_internal/lazy_library_loader.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/lazy_library_loader.cc`
Provides runtime loading of `libperfetto_android_internal.so`. Non-Windows builds use `dlopen`/`dlsym`; non-Android standalone builds require env var `PERFETTO_ENABLE_ANDROID_INTERNAL_LIB=1` to opt into loading a potentially ABI-incompatible system copy. It strips namespace prefixes before symbol lookup and never unloads the library. Risk: explicit comment says standalone use is crash-prone because the library has no stable ABI.
