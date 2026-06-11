# Research: sources/sysprof/src/libsysprof-capture/tests/test-cplusplus.cpp

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/test-cplusplus.cpp`
- Purpose: minimal C++ compatibility smoke test for the public capture header.
- Important symbols/config: only asserts `sysprof_getpagesize() > 0`; uses `assert.h`, not GLib tests.
- Dependencies/integration: validates public header can be included from C++ translation units without linkage/type issues.
- Risks/study notes: very narrow coverage; it confirms header hygiene, not API usability from C++ beyond a trivial call.
