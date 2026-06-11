# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rmw-add-sequence-readadvance.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rmw-add-sequence-readadvance.s`
- Purpose: baseline timeline test for a simple ALU op followed by memory RMW `add`, used as a contrast point for the `adc` case.
- Important configuration: same `-iterations=1 -timeline` structure and the same two-instruction shape, but without carry-flag consumption.
- Dependencies and integration: validates BtVer2 modeling for plain ALU-to-RMW sequencing, including the AGU/store resources consumed by the memory `add`.
- Risks: exact timeline and queue-wait checks are brittle, though the test is smaller and easier to reason about than the `adc` variant.
- Study notes: the same total cycles appear as in the `adc` test, but the block throughput is better (`1.0`), so this file is useful as the “no extra flag dependency” reference case.
