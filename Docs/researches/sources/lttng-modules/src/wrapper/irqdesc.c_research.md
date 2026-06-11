# Research: sources/lttng-modules/src/wrapper/irqdesc.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/wrapper/irqdesc.c`
Compatibility wrapper for `irq_to_desc`, which stopped being exported on newer kernels.

Important symbols:
`wrapper_irq_to_desc()` either calls `irq_to_desc()` directly on older/exporting kernels or lazily resolves `irq_to_desc` through kallsyms on kernels >= 5.11 with `CONFIG_KALLSYMS`.
When using symbol lookup, it wraps the call with `wrapper_irq_ibt_save()`/`restore()`.

Dependencies and integration:
Depends on `wrapper/kallsyms.h` and on IBT-related wrappers not shown here. Exported for other LTTng code needing IRQ descriptor lookup.

Risks/study notes:
If symbol lookup fails, the wrapper logs once and returns `NULL`, so callers must tolerate missing IRQ descriptions on some kernels.
