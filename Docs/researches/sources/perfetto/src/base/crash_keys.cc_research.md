# Research: sources/perfetto/src/base/crash_keys.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/crash_keys.cc`
- Purpose: manages a fixed global registry of crash keys and serializes them into text.
- Important symbols: `CrashKey::Register`, `CrashKey::ToString`, `SerializeCrashKeys`, `UnregisterAllCrashKeysForTesting`; global storage is `g_keys[32]` plus `g_num_keys`.
- Dependencies/integration/risks/study notes: uses relaxed atomics and never unregisters in production, so it optimizes for low-overhead crash reporting rather than strong consistency. Exceeding 32 registered keys only logs and drops additional keys.
