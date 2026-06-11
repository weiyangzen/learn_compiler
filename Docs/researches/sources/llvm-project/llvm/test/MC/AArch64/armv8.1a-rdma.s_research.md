# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-rdma.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-rdma.s`
- Purpose: positive and negative MC coverage for RDM/RDMA AdvSIMD instructions `sqrdmlah` and `sqrdmlsh`.
- Important symbols/configuration: accepted under `+v8.1a` and `+v8r,+rdm`; covers vector, scalar, and by-element forms with fixed encodings and line-relative diagnostic checks.
- Dependencies: feature bit `rdm`; vector-kind validation (`4h/8h/2s/4s`), scalar element validation (`h/s`), and lane range checks.
- Integration role: guards operand matcher correctness for mixed vector/scalar/by-element encodings and feature exposure outside plain `v8.1a`.
- Risks: line-relative `[[ @LINE ]]` checks are stable but sensitive to file edits; mixed invalid-qualifier cases depend on exact multi-error emission order.
- Study notes: valid by-element forms use `vN.h[idx]` or `vN.s[idx]`; rejected examples demonstrate both structural mismatches and out-of-range lane indices.
