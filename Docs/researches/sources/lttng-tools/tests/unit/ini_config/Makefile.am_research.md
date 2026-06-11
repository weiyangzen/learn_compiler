# Research: sources/lttng-tools/tests/unit/ini_config/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/ini_config/Makefile.am`
Purpose: builds the `ini_config` unit test and distributes `sample.ini` plus the shell wrapper entry in `EXTRA_DIST`. It links against TAP and `libcommon-gpl`.
Study notes: simple unit-test makefile, but it depends on static include conventions from `aminclude_static.am`. Risk is low.
