# Research: sources/pkg-config/glib/glib/gunicollate.c

Source group: `group-007625-654901709c0c`
Grouped report: `Docs/researches/groups/group-007625-654901709c0c_research.md`

## `sources/pkg-config/glib/glib/gunicollate.c`
- Purpose: implements locale-sensitive UTF-8 collation and collation-key generation, including filename-oriented sorting.
- Important symbols/config:
  - Platform branches:
    - `HAVE_CARBON`: uses Carbon `UCCompareTextDefault`, `UCGetCollationKey`, `CollatorRef`.
    - `__STDC_ISO_10646__`: assumes `wchar_t` maps to Unicode and uses `_g_utf8_normalize_wc()`, `wcscoll`, `wcsxfrm`.
    - Fallback: normalizes UTF-8, optionally converts through locale charset with `g_convert()`, then uses `strcoll`/`strxfrm`.
  - `_MSC_VER` wrapper around `strxfrm` works around MSVCR80 behavior on null/zero-length buffers.
  - `utf8_encode()` encodes transformed collation weights into byte strings for `strcmp()` comparison.
  - `COLLATION_SENTINEL "\1\1\1"` prefixes filename special cases.
- Dependencies: `locale.h`, `string.h`, optional `wchar.h`, optional Carbon APIs, and GLib modules for memory, Unicode normalization, strings, charset lookup, testing/warnings, and charset conversion.
- Integration role:
  - `g_utf8_collate()` is the direct comparator.
  - `g_utf8_collate_key()` produces stable comparable keys matching `g_utf8_collate()` semantics for the same locale/backend.
  - `g_utf8_collate_key_for_filename()` layers filename heuristics on top of generic collation keys: dots sort specially and digit runs sort numerically by encoded length/value.
- Risks:
  - Results are locale-dependent and backend-dependent by design; same inputs may sort differently across systems.
  - Carbon path keeps static `CollatorRef` state and does one-time lazy init without visible synchronization.
  - Fallback key generation prefixes `'A'` or `'B'` to distinguish transformed-locale keys from raw normalized fallback keys; callers must treat keys as opaque bytes.
  - Filename key logic stores leading-zero counts as appended single bytes, so very long zero runs can compress into non-text sentinel data rather than human-readable keys.
- Study notes:
  - Normalization mode is always `G_NORMALIZE_ALL_COMPOSE` before collation, so compatibility characters are folded before locale compare.
  - The filename sorter is not a generic “natural sort” library; it specifically special-cases `.` and ASCII digits while leaving all other substrings to the locale collation engine.
