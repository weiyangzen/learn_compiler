# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/call-latency.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/call-latency.s`
Purpose: validates the global `-call-latency` override. `callq printf` keeps the same per-instruction table entry and resource usage, but total cycles/IPC change from the default effective call latency to the custom `50` cycle value. Integration role: covers simulation-level latency knobs rather than instruction scheduling.
