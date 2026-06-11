# Research: sources/lttng-modules/src/probes/Kbuild

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/Kbuild`
Build manifest for probe modules. It conditionally adds subsystem-specific LTTng probe objects based on kernel config, kernel version, and presence of internal kernel headers.

Important symbols/configuration:
`obj-$(CONFIG_LTTNG)` entries enumerate probe modules.
Many probes are guarded by `ifneq ($(CONFIG_*),)` plus `wildcard` checks for private headers (`mm/slab.h`, `fs/ext4/*.h`, `drivers/base/regmap/trace.h`, etc.).
x86 KVM probes add extra include paths for internal KVM headers.
`CFLAGS_lttng-probe-printk.o += -Wframe-larger-than=2200` loosens stack warnings for the printk probe.

Dependencies and integration:
This file is the kernel-build compatibility matrix for the probe fleet. It explains why some probes only build against full kernel source trees and not header packages.

Risks/study notes:
Because probe availability depends on internal header presence, build outputs vary significantly across environments. Warning messages are the only user feedback for disabled probes; there is no hard failure unless core prerequisites are missing.
