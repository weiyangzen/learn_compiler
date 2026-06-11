# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-field-convert.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-field-convert.cpp`
- Purpose: converts arrays of `lttng_ust_ctl_field` ABI descriptors into the session daemon’s internal trace schema (`trace::field` / `trace::type`).
- Important symbols/configuration: `session_attributes` carries enum lookup and native byte order; the central dispatcher is `create_type_from_ust_ctl_fields()`, with helpers for integer, float, enum, string, array, sequence, struct, variant, and blob types; `create_fields_from_ust_ctl_fields()` drives whole-array conversion.
- Dependencies/integration: tightly coupled to `ust-registry` enum lookup, `ust-trace-class` ABI/byte order, `ust-field-quirks` compatibility flags, and the internal trace model types; legacy and nestable UST ABI shapes are both supported.
- Risks: conversion is exception-heavy and protocol-strict: missing null terminators, unknown encodings/bases, wrong selector types, invalid nesting, or unsupported non-empty structs all raise protocol errors; several helpers assume only flat field lookup because UST can express only empty structs here.
- Study notes: implicit field publication is important, especially for legacy sequences that synthesize a hidden length field before the visible sequence field; variant decoding relies on prior selector-field publication and optionally tolerates underscore-prefixed enum mappings for older ABI versions.
