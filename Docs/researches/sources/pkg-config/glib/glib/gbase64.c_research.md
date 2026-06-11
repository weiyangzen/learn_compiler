# Research: sources/pkg-config/glib/glib/gbase64.c

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gbase64.c`
- Implements Base64 encode/decode, including incremental streaming APIs (`g_base64_encode_step()`, `g_base64_encode_close()`, `g_base64_decode_step()`) and one-shot helpers.
- Important symbols: `base64_alphabet`, `mime_base64_rank[256]`, and the state/save protocol where partial input is carried across calls via caller-provided `gint`/`guint` slots.
- Dependencies/config: uses GLib allocation/assert/error helpers from `gtestutils.h`, `glibintl.h`, and `config.h`; otherwise pure C/string logic.
- Integration role: reusable text/binary conversion utility for other GLib subsystems and applications, with both allocation-free incremental operation and convenience allocation helpers.
- Risks/study notes: decoder ignores non-Base64 bytes by mapping them to `0xff`, so whitespace/junk is skipped rather than rejected; `g_base64_decode_inplace()` rejects very short input (`input_length > 1`); docs mention 72-column line breaking, but the encoder inserts `\n` after 19 quartets (76 chars), so documentation and code do not match.
