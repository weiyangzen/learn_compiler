# Research: sources/perfetto/src/base/time.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/time.cc`
Implements wall-clock time, per-thread CPU time, sleep, initialization hooks, formatted local time, and timezone offset parsing with heavy Windows specialization. Dependencies include build flags, Win32 timing APIs or `usleep`, and `string_utils` for timezone parsing helpers. Major risks/study points: Windows x86/x64 thread CPU time uses a cached TSC frequency estimation path with warmup/priority manipulation, `GetTimeFmt` relies on local timezone state, and `GetTimezoneOffsetMins` parses `%z` output assuming `±HHMM` format.
