# Research: sources/lttng-tools/src/bin/lttng-relayd/tcp_keep_alive.cpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/tcp_keep_alive.cpp`
- Purpose: parses relayd TCP keep-alive environment variables, detects platform support, normalizes per-platform values, and applies socket options to accepted sockets.
- Important symbols/config:
  - Global constructor-initialized state: `the_support`, `the_config`.
  - Parsing helpers: `get_env_int()`, `convert_idle_time()`, `convert_abort_threshold()`, `tcp_keep_alive_init_config()`.
  - Runtime entrypoint: `socket_apply_keep_alive_config(int socket_fd)`.
  - Env vars come from `DEFAULT_LTTNG_RELAYD_TCP_KEEP_ALIVE_*`.
- Dependencies:
  - Common secure getenv, config boolean parsing, time constants, system socket/TCP option APIs.
- Integration role:
  - Listener thread applies this to every accepted relay connection before handing it to worker threads.
  - Platform abstraction covers Linux and Solaris; unsupported platforms degrade to no-op with warnings.
- Risks:
  - Constructor-based global init means configuration is fixed very early.
  - There is a suspicious parser bug: abort-threshold parsing uses `DEFAULT_LTTNG_RELAYD_TCP_KEEP_ALIVE_MAX_PROBE_COUNT_ENV` in `get_env_int()` instead of the abort-threshold env name.
  - `setsockopt(... abort threshold ...)` uses `sizeof(the_config.max_probe_count)` instead of the abort-threshold field size; same size in practice for `int`, but semantically sloppy.
- Study notes:
  - Good file to review for config correctness rather than concurrency.
  - Solaris branches contain extra bounds/unit conversion rules.
