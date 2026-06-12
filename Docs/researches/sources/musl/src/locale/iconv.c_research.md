# Research: sources/musl/src/locale/iconv.c

## Purpose

`iconv.c` implements musl's `iconv_open()` and `iconv()` conversion engine for Unicode encodings, Japanese encodings, GB-family encodings, Big5/HKSCS, EUC-KR, and generated legacy codepages. It converts source bytes into an internal Unicode code point, then emits that code point into the requested target encoding or substitutes `'*'` for unrepresentable characters in legacy/ASCII outputs.

## Important APIs/Data Structures

- `iconv_open(const char *to, const char *from)`: resolves normalized charmap names and returns an `iconv_t` descriptor.
- `iconv(iconv_t cd, char **in, size_t *inb, char **out, size_t *outb)`: converts input to output, advancing caller-owned pointers and byte counts.
- `charmaps[]`: compact alias and mapping metadata table. Built-in special encodings use octal type tags; generated legacy codepages use packed tables.
- `legacy_chars[]`: shared Unicode lookup pool for legacy 8-bit codepages.
- `jis0208[84][94]`, `gb18030[126][190]`, `gb18030utf[][2]`, `big5[89][157]`, `hkscs[]`, `ksc[93][94]`, `rev_jis[]`: static conversion tables included from neighboring generated headers.
- `struct stateful_cd`: wraps a base descriptor plus mutable state for BOM-sensitive encodings and ISO-2022-JP.
- Packed descriptor format: stateless descriptors are odd pointer values encoding source and target charmap offsets; stateful descriptors are allocated structs whose pointer low bit is clear.

## Control Flow

`iconv_open()` first calls `find_charmap()` for source and target names. It rejects unknown names and rejects targets whose charmap type is at or above `0330`, which means this implementation decodes many legacy multibyte encodings but only encodes a narrower target set. For stateful sources (`UTF_16`, `UTF_32`, `UCS2`, `ISO2022_JP`), it allocates `struct stateful_cd`.

`iconv()` performs a two-stage loop:

1. Decode one input character into unsigned `c`.
2. Encode `c` into the target format.

The decode switch handles:

- UTF-8 through `mbrtowc`, with temporary locale forced to `UTF8_LOCALE`.
- ASCII validation.
- `wchar_t`, UTF-16/32, UCS-2, BOM-sensitive UTF-16/32/UCS-2.
- Shift-JIS, EUC-JP, and ISO-2022-JP via `jis0208` and ISO-2022 state.
- GB2312, GBK, and GB18030 via two-byte `gb18030` and four-byte `gb18030utf`/linear arithmetic.
- Big5/HKSCS via `big5` and `hkscs`.
- EUC-KR via `ksc` plus an algorithmic Hangul extension path.
- Generated 8-bit codepages through `legacy_map()`.

The encode switch supports `wchar_t`, UTF-8, ASCII/legacy codepages, Shift-JIS, EUC-JP, ISO-2022-JP, UTF-16/UCS-2, and UTF-32. Japanese reverse conversion uses `uni_to_jis()`, which binary-searches `rev_jis[]` and verifies candidates against `jis0208`.

Errors use POSIX-style `errno` values:

- `EILSEQ`: invalid input sequence.
- `EINVAL`: incomplete input sequence.
- `E2BIG`: output buffer too small.

On success, the return value counts substitutions made while encoding unsupported output characters.

## Dependencies

- Public headers: `<iconv.h>`, `<errno.h>`, `<wchar.h>`, `<string.h>`, `<stdlib.h>`, `<limits.h>`, `<stdint.h>`.
- Internal header: `"locale_impl.h"` for `CURRENT_LOCALE` and `UTF8_LOCALE`.
- Included table files: `codepages.h`, `legacychars.h`, `jis0208.h`, `gb18030.h`, `gb18030utf.h`, `big5.h`, `hkscs.h`, `ksc.h`, and `revjis.h`.
- Relies on local `mbrtowc`/`wctomb` aliases for UTF-8 conversion after forcing the current locale.

## Integration Points

- `iconv_close.c` frees allocated `struct stateful_cd` descriptors by checking the low bit convention established here.
- The table headers are intentionally not standalone; they are initializer fragments for this file's static arrays.
- Consumers call the standard iconv API and do not see the internal descriptor packing.
- Locale integration is explicit: `iconv()` temporarily assigns `CURRENT_LOCALE` to `UTF8_LOCALE` so multibyte helpers interpret UTF-8 predictably, then restores the previous locale on every exit path.
- Alias matching is fuzzy: punctuation and other non-alphanumeric separators are skipped and letters are case-insensitive.

## Risks

- The descriptor encoding assumes `malloc()` returns pointers with low bit clear and that packed `iconv_t` values fit in pointer-sized storage.
- `iconv_close()` and `iconv.c` must agree on the low-bit stateful/stateless convention.
- Table declaration dimensions must exactly match included initializer bodies.
- The implementation mutates `CURRENT_LOCALE` during conversion; incorrect restoration would leak locale state.
- `WCHAR_T` input reads through a cast from `char *` to `wchar_t *`, which may be sensitive to alignment on strict architectures.
- Special Big5-HKSCS pair handling recursively calls `iconv()`, making output-space and substitution accounting more subtle than direct single-code-point paths.
- Some target encodings substitute rather than fail for unrepresentable characters; tests must account for the returned substitution count.

## Test/Build Signals

- Building this file verifies all table includes, static declarations, and public API symbols.
- Unit tests should exercise `iconv_open()` alias normalization, unknown encoding rejection, and target rejection for decode-only encodings.
- Conversion tests should cover UTF-8, UTF-16/32 BOM handling, ASCII invalid high bytes, Japanese round trips, GB18030 two-byte and four-byte paths, Big5-HKSCS special pairs, EUC-KR table and Hangul paths, legacy substitution count, `E2BIG`, `EINVAL`, and `EILSEQ`.
- Stateful tests should reuse descriptors across calls for ISO-2022-JP and BOM-sensitive UTF-16/32 to confirm `struct stateful_cd` state persists.
