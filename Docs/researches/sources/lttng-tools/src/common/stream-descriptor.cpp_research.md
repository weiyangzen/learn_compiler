# Research: sources/lttng-tools/src/common/stream-descriptor.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/stream-descriptor.cpp`
Implements typed file-descriptor I/O wrappers. `input_stream_descriptor::read()` requires an exact byte count, `read_some()` permits partial reads, and `output_stream_descriptor::write()` requires full writes.
Dependencies include `common/readwrite.hpp`, exception helpers, and formatted error messages. Integration role is exception-based, size-safe blocking I/O on top of raw FDs.
Risks: `write()` treats short writes as failure, so it assumes blocking descriptors; `read_some()`/`write()` guard against size arguments exceeding the underlying `lttng_read`/`lttng_write` return type range.
