# Research: sources/systemtap/runtime/ptrace_compatibility.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/ptrace_compatibility.h`
Compatibility header for kernels lacking `arch_has_single_step()` / `arch_has_block_step()`. It includes `<linux/tracehook.h>` when needed and synthesizes the macros from `ARCH_HAS_SINGLE_STEP` / `ARCH_HAS_BLOCK_STEP`. Integration role is making ptrace/probing code compile across old kernels; risk is modest because unsupported platforms collapse to constant `0`, potentially disabling features silently.
