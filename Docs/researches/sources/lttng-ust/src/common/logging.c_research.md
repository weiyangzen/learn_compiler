# Research: sources/lttng-ust/src/common/logging.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/logging.c`
- Implements lazy initialization of runtime debug logging and “abort on critical” behavior from environment variables.
- Global hidden state is `lttng_ust_log_level` and `lttng_ust_log_critical_action`, each initialized once via lock-free benign races because the env input is process-invariant.
- `lttng_ust_logging_init()` composes `lttng_ust_logging_log_level_init()` and `lttng_ust_logging_log_critical_action_init()`. It intentionally uses raw `getenv()` because logging must work before `getenv.c`’s filtered cache initializes.
- Integration role is support for macros in `logging.h`; risk is limited to first-use initialization order and env-driven behavior differences across processes.
