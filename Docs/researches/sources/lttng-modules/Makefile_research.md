# Research: sources/lttng-modules/Makefile

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/Makefile`
- Purpose: top-level build driver for out-of-tree LTTng kernel modules, delegating real builds to the kernel build system.
- Key symbols/config: `KERNELDIR`, `CONFIG_LTTNG_EXPERIMENTAL_BITWISE_ENUM`, `CONFIG_LTTNG_EXPERIMENTAL_COUNTER`, `CONFIG_LTTNG_FORCE_ALIGNED_ACCESS`, `LKCPPFLAGS`, targets `modules`, `syscalls_extractor`, `modules_install`, `clean`, plus `.i`/`.o` dev targets.
- Dependencies/integration: integrates with kernel kbuild via `make -C $(KERNELDIR) M=$(PWD)/src ...`; config options are translated into `-D` defines through `KCPPFLAGS`.
- Risks/study notes: comments note Kconfig emulation in Make, so mismatches with real kernel config semantics are possible; build assumes a usable kernel build tree at `/lib/modules/$(uname -r)/build` unless overridden.
