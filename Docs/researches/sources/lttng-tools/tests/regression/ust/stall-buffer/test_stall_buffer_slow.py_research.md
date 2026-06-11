# Research: sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_slow.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_slow.py`
Purpose: verifies that `ust_app_release()` is not called merely because a traced app is slow to respond; it must happen only after the app/socket actually dies. It uses dual GDB attachments, FIFOs, and marker files to observe both sessiond and the app.
Study notes: important configuration constants are `REGISTER_TIMEOUT`, `STALL_SECONDS`, `STALL_HIT_TIMEOUT`, and `APP_GDB_HOLD_SECONDS`; it also relies on private helpers like `test_env._sessiond` and `app._process`. Main risks are fragility from private attribute use and the post-kill polling loop lacking a hard upper timeout.
