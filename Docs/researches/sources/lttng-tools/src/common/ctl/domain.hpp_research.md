# Research: sources/lttng-tools/src/common/ctl/domain.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/ctl/domain.hpp`
- Declares the domain-class to `lttng_domain_type` conversion helper.
- Important symbols:
  - `lttng::ctl::get_lttng_domain_type_from_domain_class(lttng::domain_class)`
- Dependencies: `common/domain.hpp`, public `lttng/lttng.h`.
- Integration role:
  - Header-level bridge between internal control abstractions and public C API enums.
- Risks:
  - Any new domain class requires corresponding implementation updates to avoid runtime exceptions.
- Study notes:
  - Pure declaration; all behavior is in `domain.cpp`.
