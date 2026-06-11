# Research: sources/lttng-tools/src/bin/lttng/conf.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/conf.cpp`
- Provides the `.lttngrc` configuration file implementation used to remember the default session name between CLI invocations.
- Key symbols are `get_config_file_path()`, `read_session_name_from_config()`, `create_config_file()`, `write_config()`, `config_init()`, and the two read helpers. Dependencies are C++ streams, `utils_get_home_dir()`, and `common/format.hpp`.
- Integration role is foundational for implicit-session behavior across commands. Risks/study notes: the format is intentionally minimal (`session=<name>`), `config_exists()` accepts both files and directories, and `config_init()` appends rather than rewriting structured state, so format evolution is constrained.
