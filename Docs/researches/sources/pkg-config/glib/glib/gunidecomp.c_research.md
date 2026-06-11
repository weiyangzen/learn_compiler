# Research: sources/pkg-config/glib/glib/gunidecomp.c

Source group: `group-007625-654901709c0c`
Grouped report: `Docs/researches/groups/group-007625-654901709c0c_research.md`

## `sources/pkg-config/glib/glib/gunidecomp.c`
- Purpose: implements Unicode normalization, canonical ordering, canonical/compatibility decomposition, and pairwise composition APIs.
- Important symbols/config:
  - Combining-class lookup macros: `CC_PART1`, `CC_PART2`, `COMBINING_CLASS`.
  - Hangul algorithm constants: `SBase`, `LBase`, `VBase`, `TBase`, `LCount`, `VCount`, `TCount`, `NCount`, `SCount`.
  - Core helpers:
    - `g_unicode_canonical_ordering()`
    - `decompose_hangul()`, `decompose_hangul_step()`
    - `find_decomposition()`
    - `combine_hangul()`, `combine()`
    - `_g_utf8_normalize_wc()`
  - Public APIs implemented here: `g_unichar_combining_class`, `g_unicode_canonical_decomposition` (deprecated), `g_utf8_normalize`, `g_unichar_decompose`, `g_unichar_compose`, `g_unichar_fully_decompose`.
- Dependencies: `gunicode.h`, `gunidecomp.h`, `gmem.h`, `gunicomp.h`, `gunicodeprivate.h`, plus generated decomposition/combining-class tables referenced by macros and `find_decomposition()`.
- Integration role:
  - This is the normalization engine behind public UTF-8 normalization and the internal wide-char normalization path used by collation.
  - It combines table-driven decomposition/composition with algorithmic Hangul handling to implement Unicode normalization forms.
- Risks:
  - `_g_utf8_normalize_wc()` iterates with `g_utf8_get_char()`/`g_utf8_next_char()` and performs no visible upfront validation in this file; correctness depends on callers providing valid UTF-8 or on behavior of those helpers elsewhere.
  - `g_unicode_canonical_ordering()` uses an in-place bubble/percolation strategy; simple and correct-looking, but potentially expensive for long combining sequences.
  - `find_decomposition()` and `g_unichar_decompose()` use hand-rolled binary searches, so table ordering is a hard invariant.
  - Composition removes array elements by shifting the remainder left, making recomposition O(n^2) in worst case.
- Study notes:
  - Normalization pipeline in `_g_utf8_normalize_wc()` is: decompose per code point, canonically reorder each starter segment, then optionally recombine.
  - `g_unichar_decompose()` is intentionally single-step, while `g_unichar_fully_decompose()` returns the complete flat expansion.
  - Hangul is treated separately because Unicode defines algorithmic decomposition/composition for syllables; table data covers the non-Hangul cases.
