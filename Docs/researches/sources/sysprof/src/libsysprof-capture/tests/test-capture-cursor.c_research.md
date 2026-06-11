# Research: sources/sysprof/src/libsysprof-capture/tests/test-capture-cursor.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/test-capture-cursor.c`
- Purpose: automated unit test for cursor iteration over capture data.
- Important symbols/configuration: callback `increment()`, `test_cursor_basic()` writes 100 timestamp frames then verifies `sysprof_capture_cursor_foreach()` sees 100, `test_cursor_null()` checks null-reader cursor behavior.
- Dependencies/integration: GLib test framework, writer/reader/cursor public APIs, and the clock initializer.
- Risks/study notes: this is the only visible automated test in the subset that exercises end-to-end writer→reader→cursor flow. It validates happy-path iteration, but not malformed input handling, filtering, or non-timestamp frame coverage.
