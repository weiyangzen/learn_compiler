# Research: sources/lttng-tools/tests/regression/tools/notification/sessiond_testpoints.cpp

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/notification/sessiond_testpoints.cpp`
- Purpose: preloadable sessiond-side testpoints that pause/resume notifier event consumption through a FIFO.
- Important symbols: `__testpoint_sessiond_thread_notification()`, `__testpoint_sessiond_handle_notifier_event_pipe()`, `NOTIFIER_PAUSE_PIPE_PATH`, and dynamically resolved `notifier_consumption_paused`.
- Dependencies: `lttng_pipe_named_open()`, preload injection, sessiond internal symbol names.
- Integration role: companion to `consumer_testpoints.cpp` for tests that need to back up the notification pipeline itself.
- Risks: line `static int *notifier_notif_consumption_state; ;` contains a stray extra semicolon only cosmetically; error handling after pipe reads treats any non-`EAGAIN` errno as failure.
- Study note: unlike the consumer version, there is no domain suffixing because sessiond has one notifier path.
