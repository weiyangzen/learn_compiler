# Research: sources/lttng-tools/src/bin/lttng-sessiond/sessiond-config.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/sessiond-config.hpp`
Declares the configuration model used by `sessiond-config.cpp`: `config_string`, `config_int_range`, and the large `sessiond_config` aggregate. The struct exposes daemon verbosity, agent port range, buffer sizing, booleans controlling daemon behavior, trace format, and every path/socket/consumer location used by sessiond. Integration role: shared contract for startup/config consumers. Study note: `wait_shm` explicitly distinguishes POSIX SHM object names from regular filesystem paths, which matters for UST override behavior.
