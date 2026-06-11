# Research: sources/pkg-config/glib/glib/gunicomp.h

Source group: `group-007625-654901709c0c`
Grouped report: `Docs/researches/groups/group-007625-654901709c0c_research.md`

## `sources/pkg-config/glib/glib/gunicomp.h`
- Purpose: generated Unicode composition tables used by normalization/composition code.
- Important symbols/config:
  - Index boundary constants: `COMPOSE_FIRST_START`, `COMPOSE_FIRST_SINGLE_START`, `COMPOSE_SECOND_START`, `COMPOSE_SECOND_SINGLE_START`, `COMPOSE_TABLE_LAST`.
  - Sparse lookup tables:
    - `compose_table`: maps Unicode page number to either a `compose_data` page index or a sentinel offset using `G_UNICODE_MAX_TABLE_INDEX`.
    - `compose_data[][256]`: per-page byte tables yielding composition indices.
  - Special-case tables:
    - `compose_first_single[][2]`
    - `compose_second_single[][2]`
    - `compose_array[146][31]` for general pairwise composition results.
- Dependencies: consumed by `gunidecomp.c` through the `COMPOSE_INDEX`/`combine()` logic; relies on `G_UNICODE_MAX_TABLE_INDEX` being defined elsewhere.
- Integration role: pure data backend for `g_unichar_compose()` and the recomposition pass in `_g_utf8_normalize_wc()`. It encodes both algorithmic lookup structure and Unicode-version-specific composition results.
- Risks:
  - This is dense ABI-relevant data: wrong offsets or boundary constants would silently corrupt normalization results.
  - Manual editing is high-risk because table indices are cross-coupled across multiple arrays.
  - The contents reflect a specific Unicode dataset snapshot; updates must stay synchronized with decomposition tables and header documentation.
- Study notes:
  - The split between `compose_first_single`, `compose_second_single`, and `compose_array` mirrors three lookup cases in `combine()`: one-sided special cases and full matrix lookup.
  - Hangul is not represented here; Hangul composition is algorithmic in `gunidecomp.c`.
