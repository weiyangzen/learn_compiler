# Research: sources/lttng-tools/tests/utils/testapp/signal-helper.hpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/signal-helper.hpp`
**Purpose:** header-only SIGTERM handling utility for long-running test apps. **Key symbols:** `static volatile int should_quit`, `sighandler`, `set_signal_handler()`. **Deps/integration:** included by multiple test apps that poll `should_quit` in emission loops. **Risks/study:** because `should_quit` is `static` in a header, each translation unit gets its own copy; that is fine for single-TU mains but would not share state across TUs.
