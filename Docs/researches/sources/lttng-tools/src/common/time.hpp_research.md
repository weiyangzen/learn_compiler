# Research: sources/lttng-tools/src/common/time.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/time.hpp`
Declares time constants, locale/formatting helpers, and time conversion APIs. Important macros include unit conversions and output unit strings such as `USEC_UNIT`, which depends on `locale_supports_utf8()`.
Integration role is shared numeric/time formatting infrastructure. Study note: API mixes C and C++ surfaces (`std::string` overload inside `lttng::utils`).
