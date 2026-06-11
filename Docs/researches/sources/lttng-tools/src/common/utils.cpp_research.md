# Research: sources/lttng-tools/src/common/utils.cpp

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/common/utils.cpp`
- Purpose: shared low-level utility implementation for fd/pipe helpers, directory and pid-file creation, parsing, environment/path lookup, memory-info probing, CPU mask parsing, formatting, and miscellaneous process utilities.
- Important symbols: `utils_create_pipe*_...`, `utils_close_pipe()`, `utils_stream_file_path()`, `utils_parse_size_suffix()`, `utils_parse_time_suffix()`, `utils_get_rundir()`, `utils_get_cpu_count()`, `utils_check_enough_available_memory()`, `list_open_fds()`, and human-readable formatters like `utils_string_from_size()` / `utils_string_from_period()`.
- Dependencies: POSIX I/O/syscalls, passwd/group database APIs, `/proc` parsing on Linux, `lttng_directory_handle`, secure env wrappers, dynamic buffer helpers, exception helpers, and small C++ wrappers like `input_stream_descriptor`.
- Integration role: common substrate reused across tracing daemons and libraries; in the provided subset, `utils_create_pipe_cloexec_nonblock()` is directly used by UST metadata stream setup.
- Risks: several helpers are Linux- or `/proc`-dependent; some functions intentionally return coarse fallback results (`MemTotal` when `MemAvailable` missing); `utils_create_pipe_cloexec_nonblock()` overwrites file status flags with `O_NONBLOCK` instead of OR-ing, which is acceptable for fresh pipe fds but worth remembering; `utils_get_home_dir()` uses `getpwuid()` and returns process-global data.
- Study notes: split this file mentally into clusters: fd/path helpers, parsers, OS/account lookup, CPU/memory discovery, and formatting. The newer C++-style code paths (`fmt`, exceptions, RAII wrappers) coexist with older C-style helpers.
