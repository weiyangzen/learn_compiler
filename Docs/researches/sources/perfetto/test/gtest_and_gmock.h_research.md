# Research: sources/perfetto/test/gtest_and_gmock.h

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/gtest_and_gmock.h`
Purpose: warning-suppressed umbrella include for GTest/GMock. Important configuration: compiler diagnostic push/pop, suppression of several warnings, and re-export of core gtest/gmock headers via IWYU pragmas. Dependencies: compiler support and `PERFETTO_OS_NACL` buildflag for one conditional suppression. Integration role: standardizes test includes and keeps third-party warnings from polluting builds. Study note: this is build hygiene, not runtime behavior.
