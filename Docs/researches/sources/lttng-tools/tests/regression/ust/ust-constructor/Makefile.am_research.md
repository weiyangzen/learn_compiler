# Research: sources/lttng-tools/tests/regression/ust/ust-constructor/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-constructor/Makefile.am`
Purpose: packages the constructor/destructor coverage Python tests and common helper module. It treats the directory as a Python test package by copying `__init__.py`.
Study notes: test coverage is split by C/C++ and static/shared linkage. Risk is only OOT packaging drift.
