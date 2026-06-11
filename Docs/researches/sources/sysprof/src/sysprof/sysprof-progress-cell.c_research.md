# Research: sources/sysprof/src/sysprof/sysprof-progress-cell.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-progress-cell.c`
Purpose: custom accessible percentage cell that overlays text above a trough/progress fill rather than using standard GTK progress bars. Important symbols: manual `measure`, `size_allocate`, and `snapshot` implementations; dual labels (`label` and clipped `alt_label`) create contrasting text over the filled portion; `fraction` updates visible progress width, text, and accessibility values. Dependencies: Adwaita bins, internal CSS init, GTK accessibility APIs. Integration role: richer progress display for tables/callgraphs. Risks/study notes: width allocation uses `MAX(1, width*fraction)` when visible, so tiny non-zero fractions still render one pixel; widget is fully custom, so CSS/theme assumptions matter.
