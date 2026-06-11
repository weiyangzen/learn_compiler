# Research: sources/systemtap/includes/sys/sdt-config.h.in

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/includes/sys/sdt-config.h.in`
Purpose: autoconf template for assembler capability flags consumed by SDT macro generation. Important defines are `_SDT_ASM_SECTION_AUTOGROUP_SUPPORT` and `_SDT_ASM_SECTION_RETAIN_SUPPORT`, substituted from configure-time checks. Integration role: gates how `sys/sdt.h` emits COMDAT/retain-capable sections for note metadata. Study note: this is purely build-time configuration, but ABI-relevant because section flags affect link behavior.
