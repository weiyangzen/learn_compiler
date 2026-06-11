# Research: sources/systemtap/staputil.cxx

Source group: `group-007665-f70dc04735be`
Grouped report: `Docs/researches/groups/group-007665-f70dc04735be_research.md`

## `sources/systemtap/staputil.cxx`
- Purpose: shared utility implementation for filesystem operations, path resolution, spawning processes, string handling, regex matching, architecture normalization, distro detection, and assorted small runtime helpers.
- Important symbols: file/path helpers (`get_file_size`, `copy_file`, `create_dir`, `resolve_path` via header inline, `find_executable`, `is_build_id`); process helpers (`stap_spawn`, `stap_spawn_piped`, `stap_system`, `stap_system_read`, `stap_waitpid`, `kill_stap_spawn`); parsing helpers (`tokenize*`, `split_lines`, regex wrappers); diagnostics helpers (`autosprintf`, `getmemusage`, `levenshtein_suggest`); privilege helper `run_unprivileged()`.
- Dependencies/configuration: POSIX files/process APIs, optional `debuginfod`, SystemTap SDT probes (`PROBE*`), localization macros from `staputil.h`, and `stap_sigmasker` for signal masking around process bookkeeping.
- Integration role: this is a cross-cutting support library used by both front-end and runtime-ish code. It standardizes child-process management, path lookup policy, error formatting, and common string/path transformations across the project.
- Notable behavior: `find_executable()` supports build-id lookup under `/usr/lib/.build-id` and optional debuginfod fallback; child PIDs are tracked in a signal-masked global set so cleanup code can terminate spawned subprocesses; `stap_system*` wraps `posix_spawn[p]` instead of `system()`.
- Risks: `spawned_pids_t::contains()` returns true when the pid is absent, which is inverted relative to its name and makes the `stap_waitpid()` debug warning logic suspicious; `copy_file()` casts `tmp.c_str()` to mutable `char*` for `mkstemp()`, which is undefined in standard C++11; `create_dir()` ignores its caller-provided `mode` by resetting it to `0777` inside the loop; several helpers assume `/proc` or Linux-specific layouts.
- Study notes: process helpers here overlap conceptually with `stapsh.c`’s local spawn helpers, but this file is the reusable library layer. The build-id/debuginfod path is relevant to how SystemTap resolves binaries and debuginfo targets.
