# Research: sources/lttng-tools/tests/unit/ini_config/sample.ini

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/ini_config/sample.ini`
Purpose: fixture INI file for the parser unit test. It covers a global entry, simple sections, indentation, and a section/name containing spaces.
Study notes: the exact values `42` and `another value` are asserted in the test. Risk is only fixture drift against hard-coded expectations.
