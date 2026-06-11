# Research: sources/lttng-tools/src/common/lockfile.cpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/lockfile.cpp`
- Purpose: provides singleton-style process locking through lock files, abstracting over `flock()` and POSIX record locks depending on build configuration.
- Important symbols: internal `lock_file()` with `#ifdef HAVE_FLOCK`, and exported `utils_create_lock_file(const char *filepath)` which opens the file and acquires a non-blocking exclusive lock.
- Dependencies/integration: uses `open`, `close`, `flock` or `fcntl(F_SETLK)`, logging/assert macros, and is the implementation behind the public lockfile helper in the header.
- Risks/study notes: semantics differ materially between `flock` and POSIX locks; the header explicitly documents the fork/exec caveat on non-`flock` systems; returned fd must remain open for lock lifetime.
