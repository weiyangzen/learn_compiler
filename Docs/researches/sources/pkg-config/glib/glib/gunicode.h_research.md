# Research: sources/pkg-config/glib/glib/gunicode.h

Source group: `group-007625-654901709c0c`
Grouped report: `Docs/researches/groups/group-007625-654901709c0c_research.md`

## `sources/pkg-config/glib/glib/gunicode.h`
- Purpose: public GLib Unicode/UTF-8 API surface. It defines core scalar types (`gunichar`, `gunichar2`), Unicode classification/script/break/normalization enums, and the exported functions for classification, case mapping, normalization, collation, validation, traversal, and UTF-8/UTF-16/UCS-4 conversion.
- Important symbols/config:
  - Inclusion gate: only `<glib.h>` may include it directly unless `GLIB_COMPILATION` is set.
  - ABI-facing enums: `GUnicodeType`, `GUnicodeBreakType`, `GUnicodeScript`, `GNormalizeMode`.
  - Public constants/macros: `G_UNICHAR_MAX_DECOMPOSITION_LENGTH`, `g_utf8_skip`, `g_utf8_next_char`.
  - Export/version annotations: `GLIB_AVAILABLE_IN_ALL`, `GLIB_AVAILABLE_IN_2_30`, `GLIB_DEPRECATED_IN_2_30`.
  - Private-but-declared hook: `_g_utf8_make_valid()`.
- Dependencies: `glib/gerror.h`, `glib/gtypes.h`, GLib export/deprecation macros, and callers of conversion APIs must handle `GError**`.
- Integration role: central contract that other GLib source files implement. `gunicollate.c` and `gunidecomp.c` are direct implementations of APIs declared here; downstream code depends on these exact enum values and function signatures.
- Risks:
  - Enum growth is explicitly expected for Unicode evolution; switch statements in consumers must tolerate unknown values.
  - `g_utf8_next_char` is intentionally unchecked and only safe on validated UTF-8.
  - Deprecated aliases/macros remain part of compatibility surface, so cleanup must preserve ABI.
- Study notes:
  - This header mixes pure Unicode metadata APIs (`g_unichar_type`, `g_unichar_get_script`) with locale-sensitive string APIs (`g_utf8_collate*`); those two classes have different stability expectations.
  - The normalization API exposes NFC/NFD/NFKC/NFKD through `GNormalizeMode`, which maps directly onto the implementation logic in `gunidecomp.c`.
