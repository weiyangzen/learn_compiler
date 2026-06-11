# Research: sources/lttng-ust/include/lttng/ust-arch.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-arch.h`
Purpose: architecture detection and one coarse capability decision. Important outputs are per-arch defines like `LTTNG_UST_ARCH_X86`, `...PPC64`, `...AARCH64`, fallback `LTTNG_UST_ARCH_UNKNOWN`, and `LTTNG_UST_ARCH_HAS_EFFICIENT_UNALIGNED_ACCESS` for x86/PPC. Integration role is driving alignment/packing behavior in the ring buffer ABI and other arch-specific code; risk is silent behavior changes if a target architecture is missing or misdetected.
