# Research: sources/lttng-tools/src/bin/lttng/exception.cpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/exception.cpp`
- Defines CLI-specific exception types layered on top of `lttng::runtime_error`.
- Symbols are `no_default_session_error`, `invalid_usage_error`, and `show_help_failure`; `no_default_session_error` embeds the home-directory-based `.lttngrc` path in the message.
- Integration role is error-transport for newer C++ command paths such as session lookup and help dispatch. Risk is low; the main note is that user-visible text is constructed here, not at catch sites.
