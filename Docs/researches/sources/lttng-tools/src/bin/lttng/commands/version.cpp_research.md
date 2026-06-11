# Research: sources/lttng-tools/src/bin/lttng/commands/version.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/version.cpp`
- Implements `lttng version`, with both rich TUI-style output and MI XML output.
- Key symbols are `get_wrap_width()`, `wrap_text()`, `create_version()`, `print_mi()`, and `cmd_version()`. Dependencies include generated version macros, `version-git.hpp`, MI helpers, and `common/mint.hpp` for styled terminal output.
- Integration role is presentation-focused: it packages build/version metadata for humans or tooling. The main study point is the separation between data population (`create_version`) and rendering; risk is low, though `wrap_text()` is a simple word wrapper rather than a general formatter.
