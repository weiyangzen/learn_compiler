# Research: sources/pkg-config/glib/glib/gbase64.h

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gbase64.h`
- Declares the Base64 streaming and one-shot APIs, including ownership annotations (`G_GNUC_MALLOC`) for allocating helpers.
- Important symbols: encode/decode step functions accept caller-managed `state`/`save` scratch storage, which is part of the public streaming contract.
- Dependencies/config: public GLib header gated by normal include rules; only depends on `gtypes.h`.
- Integration role: stable ABI for callers needing RFC-style Base64 encoding/decoding without pulling in higher-level facilities.
- Risks/study notes: callers must size output buffers correctly and preserve `state`/`save` across incremental calls; the header does not expose validation/error-reporting because decoding is permissive.
