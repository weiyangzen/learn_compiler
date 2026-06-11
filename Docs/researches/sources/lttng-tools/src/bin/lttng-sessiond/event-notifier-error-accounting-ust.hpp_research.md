# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-ust.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-ust.hpp`
- Purpose: declares the UST backend API and conditional stubs for builds without liblttng-ust.
- Important symbols: real API under `HAVE_LIBLTTNG_UST_CTL`, no-op inline stubs otherwise; `details::uid_entry_reference` RAII contract is documented here.
- Dependencies: shared accounting header, trigger types, `uid_t`, and compile-time UST feature macro.
- Integration role: lets common sessiond code compile in both UST-enabled and UST-disabled configurations.
- Risks: stubbed success returns assume callers never reach UST paths at runtime without UST support; behavior mismatches would be silent.
- Study notes: the comments are valuable for the intended ownership/locking model even without reading the implementation.
