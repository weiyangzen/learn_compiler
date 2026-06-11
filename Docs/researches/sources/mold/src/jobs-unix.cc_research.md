# Research: sources/mold/src/jobs-unix.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/jobs-unix.cc`

- Purpose: optional per-user global linker-process lock for Unix builds.
- Important symbols/configuration:
  - `acquire_global_lock()` activates only when `MOLD_JOBS=1`;
  - lock path is `$XDG_RUNTIME_DIR/mold-lock` or `/tmp/mold-lock-$USER`;
  - uses `open(..., O_CLOEXEC)` and `lockf(F_LOCK)`.
- Dependencies: libc/POSIX file-locking APIs, `mold.h`.
- Integration role: external resource-throttling feature for build systems that would otherwise oversubscribe mold processes.
- Risks: only the exact string `"1"` enables it; failures to open or lock are silently ignored; it enforces one process, not a general N-job semaphore.
- Study notes: `release_global_lock()` just closes the held fd.
