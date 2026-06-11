# Research: sources/systemtap/runtime/linux/regs.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/regs.c`
Purpose: architecture-specific `pt_regs` access/printing utilities and generic probe/return-probe address helpers. Key symbols/deps: `_stp_ret_addr_r`, `_stp_probe_addr`, `_stp_probe_addr_r`, many `_stp_print_regs()` variants for x86_64, i386, ia64, ppc64, aarch64, arm, s390, mips, with autoconf-controlled field naming like `STAPCONF_X86_UNIREGS`. Integration/risk/study: debugging/diagnostic backbone for register dumps and probe address extraction; main study point is how compile-time feature probes feed per-arch field selection and avoid struct-layout breakage.
