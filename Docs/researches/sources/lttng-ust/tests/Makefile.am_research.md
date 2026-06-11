# Research: sources/lttng-ust/tests/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/Makefile.am`
Purpose: top-level test suite orchestration. Important configuration: `SUBDIRS = utils unit compile benchmark regression`, TAP `LOG_DRIVER`, `TESTS` list with unit/regression programs and optional C++ test, `check-loop`; deps: Autotools TAP harness and `tests/utils/tap-driver.sh`. Integration role: central manifest wiring all test families into `make check`; risk/study note: actual runtime coverage depends on built subdirs and platform feature gates like `HAVE_CXX`.
