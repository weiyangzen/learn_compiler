# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse3.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse3.s`
- Purpose: tests SSE3 add/sub pairs, horizontal add/sub, `lddqu`, duplicate-move instructions, and `monitor/mwait`.
- Important symbols/configuration: `hadd*`/`hsub*` are 3–4 uOps and throughput 2.00; `monitor` and `mwait` are side-effecting with latency 100 and low throughput; `movddup/movshdup/movsldup` are cheap data-rearrangement ops.
- Dependencies/integration: validates both normal SSE3 datapath ops and special power/memory-monitor instructions in the Broadwell model.
- Risks: `monitor/mwait` metadata is especially fragile because they are unusual instructions with system behavior; horizontal ops also have distinct multi-uOp modeling that could change with scheduling-table cleanup.
- Study notes: concise file showing SSE3 split between ordinary vector dataflow instructions and architecturally special wait/monitor instructions.
