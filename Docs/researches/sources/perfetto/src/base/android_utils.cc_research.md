# Research: sources/perfetto/src/base/android_utils.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/android_utils.cc`
- Purpose: collects OS/device/system metadata, especially Android system properties, uname data, page/CPU/RAM counts, and a machine name.
- Important symbols: `GetAndroidProp`, `GetUtsname`, `GetSystemInfo`, `GetPerfettoMachineName`.
- Dependencies/integration/risks/study notes: relies on build flags, libc syscalls, and string/time helpers; many failures are logged and returned as empty/partial optional fields instead of hard errors. On non-Linux-like targets `SystemInfo` is intentionally sparse, and on Android property availability directly shapes output completeness.
