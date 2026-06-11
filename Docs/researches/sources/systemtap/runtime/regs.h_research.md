# Research: sources/systemtap/runtime/regs.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/regs.h`
Cross-architecture register naming/selection macros for `pt_regs`, including `REG_IP`, `REG_SP`, `REG_FP`, optional `REG_LINK`, and `SET_REG_IP`. It covers x86, ia64, powerpc, arm/aarch64, mips, riscv, and s390 variants, with an `#error` for unsupported architectures and a prototype for `_stp_print_regs`. Integration role is the common register ABI abstraction used by stack tracing and probe context code; main study point is that some architectures need masking or composite IP calculations rather than plain field reads.
