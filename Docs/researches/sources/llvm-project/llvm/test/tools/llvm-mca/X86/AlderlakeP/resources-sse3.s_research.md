# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-sse3.s

Source group: `group-007084-2bd3853b7e99`
Grouped report: `Docs/researches/groups/group-007084-2bd3853b7e99_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-sse3.s`
Purpose: regression test for Alder Lake SSE3 instruction resource modeling in `llvm-mca`, focused on the smaller SSE3-only instruction set.

Important symbols/configuration: same `llvm-mca` invocation pattern as the SSE2 file, targeting `x86_64` and `-mcpu=alderlake`. Covered instructions are `addsub*`, horizontal add/sub families, `lddqu`, duplicate-move shuffles (`movddup`, `movshdup`, `movsldup`), and privileged/power-management instructions `monitor` and `mwait`.

Dependencies/integration role: this validates that LLVM’s Alder Lake itinerary/scheduling data distinguishes low-cost simple shuffles from much heavier horizontal operations, and marks special instructions with side effects where appropriate. It also checks that memory forms add the expected load pressure and that `mwait` expands to a large multi-uop sequence.

Risks: `monitor`/`mwait` are especially sensitive because their modeling is less like normal SIMD ALU instructions and more like architectural/side-effect instructions; changes in how `llvm-mca` treats these may invalidate many check lines. Horizontal operations (`hadd*`/`hsub*`) are modeled much more expensively than `addsub*`, so incorrect table sharing would be easy to catch here.

Study notes: the file shows a clean split between simple element duplication ops (`movddup`, `movshdup`, `movsldup`) and expensive cross-lane horizontal arithmetic (`3-4` uops, throughput `2.00`). `lddqu` is modeled as a load-only variant with no extra compute pressure beyond load ports.
