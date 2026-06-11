# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-registry.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-registry.hpp`
- Purpose: declares registry-side enum abstractions plus public trace-class and event-destruction factory APIs.
- Important symbols: abstract `registry_enum` with `name`, `signedness`, `id`, LFHT node, and RCU head; templated `registry_typed_enum`; `registry_signed_enum`/`registry_unsigned_enum` aliases; factory functions for per-UID/per-PID trace classes.
- Dependencies/integration: intentionally forward-declares `lttng_ust_ctl_enum_entry` to keep this header buildable without including `<lttng/ust-ctl.h>` in always-built translation units.
- Risks/study notes: `const_rcu_protected_reference` couples object access to an RCU read lock; header comments around `extern template` are important for ABI/build hygiene.
