# Research: sources/lttng-tools/src/common/exception.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/exception.cpp`
Provides out-of-line constructors for the project’s exception hierarchy. Important symbols are `lttng::runtime_error`, `posix_error`, `allocation_failure`, `out_of_range`, `unsupported_error`, `communication_error`, `protocol_error`, `invalid_argument_error`, and `ctl::error`. Dependencies are the corresponding header, standard error categories, and `lttng_error_code`. Integration role: this is the concrete implementation behind the project’s migration from C-style status codes toward exception-based C++ paths. Study note: `posix_error` eagerly formats the strerror text into the base message, so callers do not need to preserve `errno` after throwing.
