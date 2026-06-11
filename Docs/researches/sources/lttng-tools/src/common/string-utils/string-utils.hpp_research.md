# Research: sources/lttng-tools/src/common/string-utils/string-utils.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/string-utils/string-utils.hpp`
Declares the string helper APIs from `string-utils.cpp`. Important exported ABI details are `C_LINKAGE` and `ATTR_FORMAT_PRINTF(2, 3)` on `strutils_appendf()`.
Integration role is straightforward shared utility exposure; study note: comments explain ownership rules for append helpers clearly, which matters for callers.
