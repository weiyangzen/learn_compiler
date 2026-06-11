# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rmw-adc-sequence-readadvance.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rmw-adc-sequence-readadvance.s`
- Purpose: regression-style timeline test for a two-instruction read-modify-write sequence where `adc` consumes carry/flags produced by a prior `add`.
- Important configuration: runs `llvm-mca` with `-iterations=1 -timeline`; checks total cycles, per-instruction latency/throughput, resource pressure, and explicit timeline glyphs.
- Dependencies and integration: depends on BtVer2 flag-dependency and RMW memory modeling, especially the interaction between ALU output and a memory `adc` that both loads and stores.
- Risks: highly sensitive to scheduler, dependency, or timeline rendering changes. A small change in flag read-advance or retire behavior will flip exact cycle counts and wait-time metrics.
- Study notes: compared with the plain `add` variant, this case has worse block throughput (`1.5` vs `1.0`), which makes the carry dependency the key thing being guarded here.
