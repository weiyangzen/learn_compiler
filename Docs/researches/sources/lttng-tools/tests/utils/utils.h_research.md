# Research: sources/lttng-tools/tests/utils/utils.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/utils.h`
**Purpose:** C/C++ header for the shared test utility functions and a portable `PERROR_NO_LOGGER` macro. **Key symbols:** declarations for sleep/file helpers and two `strerror_r` macro variants keyed on glibc/XSI behavior. **Deps/integration:** exported to many test apps and wrapped in `extern "C"`. **Risks/study:** macro bodies use `errno`, `fprintf`, and `strerror_r` without including their headers here, so consumers rely on prior/transitive includes.
