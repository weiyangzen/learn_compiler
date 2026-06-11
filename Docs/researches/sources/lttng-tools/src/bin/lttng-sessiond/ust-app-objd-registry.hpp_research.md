# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-objd-registry.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-objd-registry.hpp`
Header-only per-application registry from UST object descriptors to session/channel metadata needed by the notification thread. Important symbols are `channel_entry`, `session_entry`, `registration_token`, `register_session_objd()`, `register_channel_objd()`, and `lookup_{session,channel}()`; dependencies are `app_session_identifier`, `optional`, STL maps, and a mutex. Integration role: decouples notification handling from session locks/orchestrators by storing plain copied identifiers and precomputed channel keys at objd creation time. Study note: token destruction removes entries automatically, so registry correctness depends on token ownership matching object lifetime.
