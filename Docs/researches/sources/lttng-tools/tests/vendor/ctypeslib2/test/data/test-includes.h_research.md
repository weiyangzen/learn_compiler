# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-includes.h

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-includes.h`
Purpose: inclusion fixture that directly includes `test-records.c` and adds `struct Name3` containing `struct Name *ptr;`. It checks whether indirect dependencies are retained or filtered depending on CLI include flags.

Risk/study note: including a `.c` file is intentional here to maximize visible declarations; it is a test artifact, not a style example.
