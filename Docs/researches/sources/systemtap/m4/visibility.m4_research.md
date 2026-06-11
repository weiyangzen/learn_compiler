# Research: sources/systemtap/m4/visibility.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/visibility.m4`
Purpose: `gl_VISIBILITY` checks support for `-fvisibility=hidden` and GCC visibility attributes. Important symbols: `CFLAG_VISIBILITY`, `HAVE_VISIBILITY`, cache vars `gl_cv_cc_vis_werror`, `gl_cv_cc_visibility`. Dependencies: GCC-like compiler behavior and compile tests. Integration role: enables hidden/default symbol-visibility optimization for bundled intl or other C objects. Risks/study notes: warnings are promoted with `-Werror` to avoid false positives; still compiler-family specific.
