# Research: sources/lttng-tools/src/bin/lttng-sessiond/sessiond-config.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/sessiond-config.cpp`
Purpose: owns `sessiond_config` default construction, environment overrides, path derivation, path resolution, teardown, and debug logging for the session daemon. Important symbols are `sessiond_config_build_defaults`, `config_string_set[_static]`, `sessiond_config_init/apply_env_config/resolve_paths/log`; dependencies include `common/defaults.hpp`, `utils_get_rundir()`, `utils_expand_path()`, `lttng_secure_getenv()`, and `ust::app_sock_filename()/app_wait_shm_filename()`. Integration role: centralizes runtime paths for sockets, SHM names, consumers, PID/lock files, and trace-format selection before other subsystems start. Risks/study notes: ownership is encoded by `config_string.should_free`, so mixed static/dynamic assignment must stay correct; UST override paths switch `wait_shm.is_regular_path`; env parsing is strict for timeout and trace format but many other env values are trusted as raw paths.
