# Research: sources/lttng-tools/src/common/exception.hpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/exception.hpp`
Defines the exception hierarchy, source-location carrier, and throw-helper macros used across the C++ portions of the project. Key items are `LTTNG_MAY_THROW`, `LTTNG_SOURCE_LOCATION()`, the `LTTNG_THROW_*` macros, `source_location`, the exception classes, and the `fmt::formatter<lttng::source_location>` specialization. Dependencies include `lttng-error.h`, `c_string_view`, `vendor/optional.hpp`, standard exception headers, and `fmt`. Integration role: this header standardizes how new C++ code reports failures with both human-readable text and structured source provenance. Risks/study notes: the macros bake file/function/line at throw sites, which is useful for diagnostics but means error messages may intentionally omit location unless handlers log `source_location` explicitly.
