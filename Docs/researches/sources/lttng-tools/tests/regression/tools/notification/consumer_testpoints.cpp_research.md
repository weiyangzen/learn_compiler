# Research: sources/lttng-tools/tests/regression/tools/notification/consumer_testpoints.cpp

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/notification/consumer_testpoints.cpp`
- Purpose: preloadable consumerd testpoints that expose a named FIFO to pause/resume data consumption.
- Important symbols: `__testpoint_consumerd_thread_data()`, `__testpoint_consumerd_thread_data_poll()`, `pause_pipe_path`, and dynamically resolved `data_consumption_paused` / `lttng_consumer_get_type`.
- Dependencies: consumer-only symbols found via `dlsym(nullptr, ...)`, `lttng_pipe_named_open()`, and `CONSUMER_PAUSE_PIPE_PATH`.
- Integration role: fault-injection/control channel used by notification tests that need to manipulate buffer fill level deterministically.
- Risks: relies on symbol names in daemon binaries; only freshest FIFO byte wins because reads purge the pipe; destructor unlinks the FIFO unconditionally.
- Study note: domain suffix selection (`kernel`, `ust32`, `ust64`) is encoded here.
