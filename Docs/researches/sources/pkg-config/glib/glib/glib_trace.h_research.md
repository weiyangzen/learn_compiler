# Research: sources/pkg-config/glib/glib/glib_trace.h

Source group: `group-007616-85fd725b4fe1`
Grouped report: `Docs/researches/groups/group-007616-85fd725b4fe1_research.md`

## `sources/pkg-config/glib/glib/glib_trace.h`
- **Purpose:** Compile-time wrapper for DTrace/SystemTap probe insertion.
- **Important symbols/configuration:** Requires `config.h` first via `SIZEOF_CHAR` check; gates behavior on `HAVE_DTRACE`; defines `TRACE(probe)` as either `probe` or empty.
- **Dependencies/integration:** Includes generated `glib_probes.h` only when tracing support is enabled.
- **Risks:** Inclusion order is mandatory. If build configuration omits `HAVE_DTRACE`, all probe sites compile away.
- **Study notes:** This is a minimal indirection layer so callsites can write `TRACE(...)` without sprinkling `#ifdef HAVE_DTRACE` everywhere.
