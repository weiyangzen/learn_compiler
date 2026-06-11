# Research: sources/pkg-config/glib/glib/gqsort.c

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/gqsort.c`
Implements `g_qsort_with_data()` as a stable mergesort derived from glibc, not a quicksort despite the name. Core pieces are `msort_with_tmp()` and `msort_r()`, which choose specialized copy paths (`var` cases for 32-bit, 64-bit, word-sized, indirect pointer sorting for large element sizes) and allocate temporary storage on stack or heap depending on size. Dependencies include GLib allocators, `galloca`, and `GCompareDataFunc`. Risks/study notes: performance hinges on element size/alignment and indirect-sort thresholds; stability is guaranteed here, which is the key behavioral difference from standard `qsort`.
