# Research: sources/lttng-tools/src/common/ctl/domain.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/ctl/domain.cpp`
- Implements conversion from internal `lttng::domain_class` to public `lttng_domain_type`.
- Important symbols:
  - `lttng::ctl::get_lttng_domain_type_from_domain_class()`
  - Covers kernel, UST, JUL, Python logging, Log4j, and Log4j2.
- Dependencies: public `lttng/domain.h`, internal `common/ctl/domain.hpp`, exception helpers.
- Integration role:
  - Translation shim between modern internal typed domain representation and legacy/public control API enum.
- Risks:
  - Default branch throws invalid-argument for unsupported future enum values; callers must be exception-safe.
  - Exception message text says conversion is from `lttng_domain_type enum` to `lttng::domain_class`, which appears reversed.
- Study notes:
  - Small but protocol-facing utility; enum coverage must track any future `domain_class` expansion.
