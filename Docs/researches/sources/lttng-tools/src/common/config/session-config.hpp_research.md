# Research: sources/lttng-tools/src/common/config/session-config.hpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/config/session-config.hpp`
- Purpose: declares the public config loader entry point and the XML writer helper API used to emit session configuration files.
- Important symbols/configuration: `config_load_session_override_attr` carries output/session-name overrides; `struct config_writer` is opaque; `config_load_session()` documents default search order (`$HOME/.lttng/sessions`, then `/etc/lttng/sessions` via configured macros).
- Dependencies: includes the session ABI header and common macros; intentionally keeps implementation details out of the interface.
- Integration role: this is the stable boundary other components call to load session XML or serialize it without depending on libxml internals.
- Risks: override fields are raw mutable `char *` pointers with no ownership semantics documented here; consumers must know lifetime rules from usage, not from type design.
- Study notes: pair with `session-config.cpp`; the header is small, but the doc comments capture expected loader behavior and search precedence.
