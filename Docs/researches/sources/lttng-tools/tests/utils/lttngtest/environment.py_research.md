# Research: sources/lttng-tools/tests/utils/lttngtest/environment.py

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/lttngtest/environment.py`
Purpose: test harness for spawning isolated LTTng environments, helper daemons, traced test apps, and Babeltrace-based trace inspection. It is the operational core behind Python tests.

Important symbols/configuration: `TemporaryDirectory` preserves or deletes temp trees based on `LTTNG_TEST_PRESERVE_TEST_ENV*`; `_Environment` creates temporary `LTTNG_HOME`/`LTTNG_RUNDIR`, launches `lttng-sessiond` and `lttng-relayd`, tracks dummy users/groups, and exposes paths/ports; `_WaitTraceTestApplication` and `WaitTraceTestApplicationGroup` coordinate trace emission using filesystem sync points; `_LiveViewer` drives `bt2` live sessions and connection polling; helpers like `count_events`, `parallel_count_events`, `validate_trace`, `kernel_module`, `online_cpus`, and `test_environment()` support trace verification and scoped cleanup.

Dependencies/integration: heavy dependence on `bt2`, `subprocess`, filesystem sync files, repo-built binaries under `src/bin/...` and `tests/utils/testapp/...`, plus external tools such as `ldd`, `runuser`, `taskset`, `modprobe`, `useradd`, `groupadd`, `gdbserver`, and `gdb`. It integrates directly with `logger._Logger` and is the environment backend consumed by `lttng.py`.

Risks: pervasive destructor-based cleanup (`__del__`) is timing/interpreter-shutdown sensitive; several constructors use `tempfile.mktemp`, which is race-prone; busy-wait polling is common; `taskset_anycpu()` can spin forever on repeated failure; `create_dummy_user/group()` and kernel-module handling are destructive and privilege-sensitive; one obvious bug is `_launch_lttng_relayd()` raising with `stderr.read()` even though only `_ldd.stderr` exists in scope.

Study notes: this file also documents many test control contracts through env vars (`LTTNG_TEST_VERBOSE_*`, `TEST_NO_SESSIOND`, `LTTNG_SESSIOND_ENV_VARS`, `LTTNG_RELAYD_ENV_VARS`, teardown timeout knobs). For ABI/tooling relevance, note the explicit sessiond XSD path injection and the use of Babeltrace message classes to count event and discarded-event messages.
