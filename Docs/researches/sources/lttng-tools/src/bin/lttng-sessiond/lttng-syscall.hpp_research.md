# Research: sources/lttng-tools/src/bin/lttng-sessiond/lttng-syscall.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/lttng-syscall.hpp`
- Purpose: declares the syscall record type and table/list APIs.
- Important symbols: `struct syscall` stores syscall index, bitness, fixed-size name buffer, and hash node; constructor validates name length via `lttng_strncpy` and throws on overflow.
- Dependencies/configuration: uses exception helpers, hashtable support, `c_string_view`, and `lttng/event.h`.
- Integration role: schema header for the global syscall table built in `lttng-syscall.cpp`.
- Risks/study notes: `SYSCALL_NAME_LEN` is fixed at 255 and is baked into both parsing and storage logic.
