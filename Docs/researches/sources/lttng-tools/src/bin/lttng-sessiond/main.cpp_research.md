# Research: sources/lttng-tools/src/bin/lttng-sessiond/main.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/main.cpp`
- Purpose: main session daemon bootstrap/teardown orchestration, CLI/config parsing, resource setup, thread launch, signal handling, consumer spawning, and final cleanup.
- Important symbols: `set_option()` maps CLI/config options into `the_config`; `_main()` initializes config/env, validates runtime UST control version, creates rundirs/sockets/pipes, launches run-as worker, health/notification/timer/rotation/client/UST/app/agent/hotplug threads, optionally spawns consumers, loads sessions, waits on the main quit pipe, then performs ordered teardown including session destruction, trigger unregistration, RCU barriers, kernel cleanup, and module unloading.
- Dependencies/configuration: depends on most of sessiond: consumer management, kernel setup, notification thread, rotation thread, agent thread, config loading, modprobe, error accounting, UST trace class index, run-as worker, systemd notifications, tracepoint loading, and many Unix process/signal APIs.
- Integration role: this is the process-level state machine for the daemon.
- Risks/study notes: startup and teardown ordering are critical and extensively encoded in comments; many failure paths jump into shared teardown labels. Security-sensitive options refuse setuid/setgid-sourced values. `check_trace_self_blocking()` enforces a specific anti-self-deadlock invariant when `LTTNG_UST_ALLOW_BLOCKING` is set.
