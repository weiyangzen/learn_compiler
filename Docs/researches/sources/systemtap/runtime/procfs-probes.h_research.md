# Research: sources/systemtap/runtime/procfs-probes.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/procfs-probes.h`
Defines the small `_stp_procfs_data` buffer descriptor and default `STP_PROCFS_BUFSIZE`. The comment notes this struct “really should go here,” implying translation-order coupling elsewhere. Integration role is shared ABI between procfs write/read plumbing and generated probe code; risk is low, mainly that buffer sizing inherits `MAXSTRINGLEN`.
