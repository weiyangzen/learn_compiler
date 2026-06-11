# Research: sources/perfetto/python/tools/heap_profile.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/heap_profile.py`
Purpose: heap profiling CLI for Android and host Linux, with trace recording, optional symbolization/deobfuscation, and pprof extraction.

Important symbols/configuration: large shared argument surface controls interval, targets by pid/name, continuous dumps, heaps, blocking behavior, SELinux/simpleperf, symbolization, and output. `linux_main()` uses `tracebox` plus `LD_PRELOAD=libheapprofd_glibc_preload.so`; Android path shells out to `perfetto`. `process_trace()` concatenates raw trace with symbol/deobfuscation packets before `traceconv profile`.

Dependencies/integration: depends on Perfetto prebuilts, `adb`, host toolchain, and multiple environment variables like `PERFETTO_BINARY_PATH`, `ANDROID_PRODUCT_OUT`, and `PERFETTO_PROGUARD_MAP`.

Risks/study notes: substantial platform branching and subprocess orchestration make it operationally complex. Many checks are front-loaded, but runtime failures are still mostly surfaced as subprocess errors.
