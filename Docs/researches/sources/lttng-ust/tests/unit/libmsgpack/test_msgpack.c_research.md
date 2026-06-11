# Research: sources/lttng-ust/tests/unit/libmsgpack/test_msgpack.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/libmsgpack/test_msgpack.c`
Purpose: byte-precise TAP test for msgpack writer output across nil, strings, signed/unsigned integers, doubles, arrays, maps, and nested structures. Important symbols: many expected byte arrays, helper functions using `lttng_msgpack_writer_*`, `NUM_TESTS 23`; deps: `common/msgpack/msgpack.h`, `tap.h`. Integration role: golden-output regression suite for serialization ABI; risk/study note: comments say expected values were derived from `json2msgpack`, but integer-width behavior is manually adjusted to library conventions.
