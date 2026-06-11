# Research: sources/lttng-tools/src/bin/lttng/loglevel.hpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/loglevel.hpp`
- Declares the loglevel conversion/parsing API for all supported logging domains.
- Important surface area is the per-domain `name_to_value`, `parse_range_string`, and `value_to_name` functions.
- Integration role is purely interface-level; callers use it to convert CLI strings into ABI-facing enum values. Study note: the API consistently returns `bool` for range parsing and `int` for single-name conversion.
