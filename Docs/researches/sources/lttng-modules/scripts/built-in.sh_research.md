# Research: sources/lttng-modules/scripts/built-in.sh

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/scripts/built-in.sh`
Purpose: grafts `lttng-modules` into a kernel source tree for built-in compilation. Important actions: canonicalizes kernel dir, symlinks repo as `${KERNEL_DIR}/lttng`, appends `source "lttng/src/Kconfig"` to kernel `Kconfig`, and patches either `Kbuild` or `Makefile` depending on kernel version. Dependencies/integration: directly mutates kernel tree build files; bridges this repo into in-tree kernel builds. Risks/study notes: not idempotent with respect to repeated `echo >>`; repeated runs can duplicate entries, and it assumes specific `Kbuild`/`Makefile` patterns.
