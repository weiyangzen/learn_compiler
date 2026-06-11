# Research: sources/systemtap/testsuite/systemtap.syscall/swap.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/swap.c`
Purpose: `swapon`/`swapoff` decoder coverage using a nonexistent file so calls fail safely without requiring real swap setup. Important symbols are swap priority flag encodings (`SWAP_FLAG_PREFER`, `SWAP_FLAG_PRIO_SHIFT/MASK`, optional `SWAP_FLAG_DISCARD`) and `mlockall`.  
Dependencies/integration: none beyond syscall availability. Risks/study notes: file carefully explains why semantic success is undesirable here.
