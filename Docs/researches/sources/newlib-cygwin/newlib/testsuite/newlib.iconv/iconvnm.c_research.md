# Research: sources/newlib-cygwin/newlib/testsuite/newlib.iconv/iconvnm.c

## Purpose
This test checks iconv encoding-name normalization and rejection. It verifies accepted aliases/case variations for one enabled encoding and verifies malformed names fail.

## Important APIs/Data Structures
`good_names[]` is selected by compile-time encoding macros, and `bad_names[]` contains invalid spellings and empty/separator-only names. The test uses `iconv_open`, `iconv_close`, `setenv`, and `CHECK`.

## Control Flow
When iconv is enabled, `main` sets `NLSPATH` to `./`, attempts to open conversions from `good_names[i]` to `good_names[0]`, counts failures, then attempts invalid names and counts unexpected successes. If any count is nonzero, it aborts; otherwise it exits 0. If iconv is disabled, an alternate `main` prints a skip message and exits 0.

## Dependencies
The file depends on `<iconv.h>`, `<errno.h>`, `<newlib.h>`, `check.h`, environment support, and at least one `_ICONV_FROM_ENCODING_*` macro to populate `good_names`.

## Integration Points
It integrates with the newlib iconv testsuite and focuses on the name parser rather than conversion output. It complements the Japanese and Russian byte-vector conversion tests.

## Risks
If no supported encoding macro populates `good_names` while `_ICONV_ENABLED` is true, the code would index an empty array. The test's failure message has a typo (`FAILTURES`), and invalid-name expectations may need updates if iconv intentionally accepts more aliases.

## Test/Build Signals
Success prints `... PASSED` attempts and exits 0. Any accepted bad name or rejected good alias increments `failed` and eventually aborts.
