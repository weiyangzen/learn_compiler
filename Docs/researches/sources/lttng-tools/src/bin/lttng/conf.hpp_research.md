# Research: sources/lttng-tools/src/bin/lttng/conf.hpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/conf.hpp`
- Declares the CLI config API and fixes `CONFIG_FILENAME` as `.lttngrc`.
- Important exported functions are `config_destroy*`, `config_exists`, `config_init`, `config_add_session_name`, and the two session-name readers.
- Integration role is simple but wide: many commands indirectly depend on these functions through `utils.cpp`. Notable study point: `config_init`’s declaration names its parameter `path`, but the implementation uses it as a session name.
