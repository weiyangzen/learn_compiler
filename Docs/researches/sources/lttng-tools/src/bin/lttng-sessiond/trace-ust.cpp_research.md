# Research: sources/lttng-tools/src/bin/lttng-sessiond/trace-ust.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/trace-ust.cpp`
Runtime compatibility check between `liblttng-ust-ctl.so` and the build’s `VERSION_MAJOR/MINOR`. Integration role: early guard against mixing incompatible UST control libraries. Risk/study note: only major/minor are enforced; patch-level mismatches are tolerated.
