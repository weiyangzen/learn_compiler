# Research: sources/uclibc-ng/libintl/libintl.c

## Purpose
Implements trivial public-domain gettext/libintl stubs for environments that need the symbols but do not provide real message catalog translation.

## Important APIs/Data Structures
Exports `gettext`, `dgettext`, `dcgettext`, `ngettext`, `dngettext`, `dcngettext`, `textdomain`, `bindtextdomain`, `bind_textdomain_codeset`, `_nl_expand_alias`, and `_nl_msg_cat_cntr`. The plural APIs choose singular only when `n == 1`. `textdomain` accepts only `messages`; `bindtextdomain` accepts only a root directory; `bind_textdomain_codeset` accepts only UTF-8 but still returns `NULL`.

## Control Flow
Translation functions return the original message strings. Domain/category parameters are ignored where possible. Validation APIs set `errno = EINVAL` for unsupported domains, directories, or codesets. The GNU libintl compatibility symbols at the end satisfy configure tests used by bundled tools such as gdb.

## Dependencies
Depends on `<stdlib.h>`, `<string.h>`, and `<errno.h>`. It uses `strcmp` and `strcasecmp` for validation.

## Integration Points
Built by `libintl/Makefile.in` when `UCLIBC_HAS_LIBINTL=y`; downstream packages can link against libintl symbols without pulling in a full gettext runtime.

## Risks
Applications expecting real catalogs, locale lookup, or codeset conversion will only receive original strings. `bind_textdomain_codeset` returning `NULL` even for accepted UTF-8 may surprise callers that expect the selected codeset string.

## Test/Build Signals
Build signal is successful libintl symbol export. Test signals should check identity returns, plural selection, `EINVAL` on unsupported domain/dir/codeset, and presence of `_nl_expand_alias`/`_nl_msg_cat_cntr` for configure probes.
