# Research: sources/lttng-tools/src/bin/lttng-sessiond/globals.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/globals.cpp`
- Purpose: defines sessiond-wide global variables declared elsewhere and initializes the daemon UUID at process startup.
- Important symbols: `the_sessiond_uuid`, `the_trace_class_index`, consumer command fds, health handle, notification/rotation thread handles, agent hash tables, tracer version globals, hotplug/app command queues, `the_config`, and three `consumer_data` instances.
- Dependencies/configuration: constructor function `init_sessiond_uuid()` calls `lttng_uuid_generate()` before `main()`; failure logs and aborts immediately.
- Integration role: central storage for cross-thread/process state referenced throughout `main.cpp`, kernel setup, consumer management, and UST handling.
- Risks/study notes: this is mutable global state with minimal encapsulation; startup ordering matters because the UUID is generated via constructor attribute before normal initialization code.
