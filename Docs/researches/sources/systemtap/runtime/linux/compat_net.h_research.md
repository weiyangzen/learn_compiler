# Research: sources/systemtap/runtime/linux/compat_net.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/compat_net.h`
Purpose: supplies missing networking constants on older kernels. Key symbols/deps: fallback definitions for `SYS_SENDMMSG`, `SHUT_RD`, `SHUT_WR`, `SHUT_RDWR` after including `<linux/net.h>`. Integration/risk/study: purely header-level compatibility shim; safe because it only defines absent macros.
