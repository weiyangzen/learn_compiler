# Research: sources/pkg-config/glib/glib/gchecksum.c

Source group: `group-007612-8c76a73ba55d`
Grouped report: `Docs/researches/groups/group-007612-8c76a73ba55d_research.md`

## `sources/pkg-config/glib/glib/gchecksum.c`
- Purpose: implements GLib’s checksum engine behind `GChecksum`, with incremental and one-shot hashing for `MD5`, `SHA-1`, `SHA-256`, and `SHA-512`.
- Important symbols: `GChecksum` stores `type`, cached `digest_str`, and a union of per-algorithm state structs (`Md5sum`, `Sha1sum`, `Sha256sum`, `Sha512sum`); `digest_to_string()` produces lower-case hex, explicitly ABI-relevant via `hex_digits[]`.
- Algorithm internals: each hash has `*_sum_init()`, `*_sum_update()`, `*_sum_close()`, `*_sum_to_string()`, and `*_sum_digest()`; endianness is handled with `md5_byte_reverse` vs `sha_byte_reverse`.
- Public integration role: backs `g_checksum_new/reset/copy/free/update/get_string/get_digest` plus convenience wrappers `g_compute_checksum_for_data/string/bytes`; calling `get_string()` or `get_digest()` closes the state and prevents further updates.
- Dependencies: GLib allocation and utility APIs (`g_slice_*`, `g_new`, `g_free`, `g_strdup`, `g_bytes_get_data`), assertions/guard macros, and `GChecksumType` from the header.
- Risks: MD5 and SHA-1 remain exposed for compatibility but are weak for security-sensitive uses; several implementations are macro-heavy/unrolled and easy to break during maintenance; `sha512_sum_update()`’s high-word carry logic is subtle and worth scrutiny for very large inputs.
- Study notes: the file is a self-contained crypto implementation rather than a wrapper over OpenSSL/libgcrypt, so portability and ABI stability matter more than using platform crypto backends.
