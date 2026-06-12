# Research: sources/uclibc-ng/libiconv/iconv.c

## Purpose
Provides a compact iconv implementation adapted from musl and libiconv-tiny. It converts between UTF, UCS, selected CJK stateful encodings, and packed legacy single-byte code pages.

## Important APIs/Data Structures
Public APIs are `iconv_open`, `iconv`, and `iconv_close`. Internal data structures include the packed `charmaps` alias/table blob, `legacy_chars`, `jis0208`, `rev_jis`, and `struct stateful_cd { iconv_t base_cd; unsigned state; }` for BOM- and ISO-2022-JP-stateful conversions. Helpers include `find_charmap`, `fuzzycmp`, `combine_to_from`, endian `get_16`/`put_16`/`get_32`/`put_32`, UTF-8 encode/decode validators, `legacy_map`, and `uni_to_jis`.

## Control Flow
`iconv_open` fuzzily resolves names, rejects unsupported output charmaps with type codes at or above GB18030, encodes stateless descriptors in pointer bits, and allocates `stateful_cd` for UTF-16/UTF-32/UCS2 auto-endian and ISO-2022-JP input. `iconv` decodes each input character to a Unicode scalar based on source type, handles state/BOM/escape sequences, then encodes to the target type, substituting `*` and counting substitutions where exact output is unavailable. Error exits set `EILSEQ`, `EINVAL`, or `E2BIG`. `iconv_close` currently returns success without freeing stateful descriptors.

## Dependencies
Depends on libc headers for iconv, errno, wchar, string operations, allocation, limits, directories, mmap/stat/fcntl/unistd, and stdint. It includes `codepages.h`, `legacychars.h`, `jis0208.h`, and `revjis.h` through the private include path supplied by the makefile.

## Integration Points
Built by `libiconv/Makefile.in` when `UCLIBC_HAS_LIBICONV=y`. Its tables define the supported encoding universe, so build integration is tightly coupled to the generated include files in `libiconv/include`.

## Risks
`iconv_close` does not free allocated `stateful_cd` objects, so repeated stateful opens can leak unless handled elsewhere. Output support rejects some charmaps even though input decoding exists. UTF-8 validation deliberately rejects overlong, surrogate, illegal, and 5/6-byte sequences. Descriptor packing relies on low-bit pointer assumptions.

## Test/Build Signals
Build signals are successful compilation with `-Ilibiconv/include` and no missing table includes. Test signals should cover alias matching, UTF-8 invalid/starved sequences, ASCII `EILSEQ`, `E2BIG`, UTF-16/UTF-32 BOM state, ISO-2022-JP escape state, JIS mappings, substitution counts, and stateful open/close leak checks.
