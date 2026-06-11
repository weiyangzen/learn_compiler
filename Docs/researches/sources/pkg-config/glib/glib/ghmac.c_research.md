# Research: sources/pkg-config/glib/glib/ghmac.c

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/ghmac.c`
Implements HMAC on top of `GChecksum` for MD5, SHA1, and SHA256 only. Core symbols: `_GHmac` with two checksum states (`digesti` for inner, `digesto` for outer), `g_hmac_new()` constructing RFC-style ipad/opad state, copy/ref/unref, `g_hmac_update()`, finalizers `g_hmac_get_string()`/`g_hmac_get_digest()`, and convenience wrappers `g_compute_hmac_for_data/string()`. Dependencies are `gchecksum`, `g_alloca`, `gatomic`, `gslice`, `gmem`; integration role is secure keyed-digest utility layered within GLib rather than exposing raw crypto primitives. Risks/study notes: supported algorithms are hardcoded in the `switch`; finalization mutates internal state and conceptually closes the HMAC; there is no visible zeroization of key-derived stack/buffer data after use.
