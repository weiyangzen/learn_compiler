# Research: sources/systemtap/runtime/linux/compat_structs.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/compat_structs.h`
Purpose: provides architecture-specific compat ABI structs absent from old public headers. Key symbols/deps: `stack_32_t`/`stack_t32`, multiple `compat_siginfo_t` definitions for `__powerpc64__`, `__s390x__`, `__aarch64__`, and `<asm/ia32.h>` include for `__x86_64__`. Integration/risk/study: critical for mixed 32/64-bit task inspection; risk is ABI drift because these structs must match kernel/user compat layouts exactly.
