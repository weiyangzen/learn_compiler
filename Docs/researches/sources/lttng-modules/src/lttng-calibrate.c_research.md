# Research: sources/lttng-modules/src/lttng-calibrate.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-calibrate.c`
- Purpose: minimal ABI entry point for probe calibration; currently only exercises a noinline empty kretprobe target.
- Important symbols: `lttng_calibrate_kretprobe()`, `lttng_calibrate()`, `LTTNG_KERNEL_ABI_CALIBRATE_KRETPROBE`.
- Dependencies/integration: tied to userspace ABI struct `lttng_kernel_abi_calibrate`; returns `-EINVAL` for unsupported calibration types.
- Risks/study notes: this file is intentionally tiny; actual calibration semantics live elsewhere in the probe machinery.
