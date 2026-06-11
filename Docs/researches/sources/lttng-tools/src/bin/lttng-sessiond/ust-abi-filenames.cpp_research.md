# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-abi-filenames.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-abi-filenames.cpp`
Thin wrappers returning UST ABI-controlled filename constants `LTTNG_UST_SOCK_FILENAME` and `LTTNG_UST_WAIT_FILENAME`. Integration role: isolates filename lookup behind sessiond namespace functions so config code does not directly depend on macro names. Study note: values come from `lttng/ust-ctl.h`, tying endpoint naming to the supported UST ABI.
