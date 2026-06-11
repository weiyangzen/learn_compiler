# Research: sources/lttng-modules/include/instrumentation/events/arch/x86/exceptions.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/instrumentation/events/arch/x86/exceptions.h`
- Purpose: tracepoint definitions for x86 page-fault exception events with optional bitwise-enum decoding.
- Key symbols/config: local fallback `X86_PF_*` enum for older kernels, `LTTNG_TRACEPOINT_ENUM(lttng_x86_pf_error_code)`, `x86_exceptions_class`, instances for `page_fault_user` and `page_fault_kernel`.
- Dependencies/integration: depends on kernel version macros and, for newer kernels, upstream `asm/traps.h` constants.
- Risks/study notes: emitted field narrows `error_code` to `unsigned char`; comments note only low bits are currently represented, so future kernel expansion would need updates.
