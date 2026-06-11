# Research: sources/perfetto/src/android_internal/lazy_library_loader.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/lazy_library_loader.h`
Declares `LazyLoadFunction` and macro `PERFETTO_LAZY_LOAD(FUNCTION, VAR_NAME)`. Purpose is to hide `reinterpret_cast` boilerplate for dynamically loaded exported C functions. Study note: the comment assumes target symbols are declared `extern "C"` and therefore unmangled.
