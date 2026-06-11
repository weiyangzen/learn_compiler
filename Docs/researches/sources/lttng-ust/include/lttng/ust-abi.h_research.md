# Research: sources/lttng-ust/include/lttng/ust-abi.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-abi.h`
Purpose: defines the socket/control-plane ABI shared by `liblttng-ust`, sessiond, and consumerd. Important content includes version constants (`LTTNG_UST_ABI_MAJOR_VERSION = 11`), many packed fixed-size structs with static size assertions, enums for instrumentation/loglevel/context/object/counter types, and numeric command IDs such as `LTTNG_UST_ABI_SESSION`, `...EVENT`, `...FILTER`, and counter commands. Integration role is wire-format and shared-memory contract definition; risk is extreme ABI sensitivity, especially around packed layouts, variable-length tails, and backward-compatibility rules described in comments.
