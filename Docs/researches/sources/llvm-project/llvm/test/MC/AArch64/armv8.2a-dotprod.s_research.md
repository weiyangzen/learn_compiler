# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-dotprod.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-dotprod.s`
- Purpose: full positive/negative coverage for `udot` and `sdot`, both whole-vector and by-element, including feature enablement via many CPUs.
- Important symbols/configuration: accepted with `+dotprod`, several Cortex/Neoverse/Ampere CPUs, and `+v8r,+dotprod`; rejected with `-dotprod` or plain `+v8.2a/+v8r`.
- Dependencies: CPU feature tables, instruction encodings, alias acceptance for uppercase vector type suffixes.
- Integration role: regression net for target-feature propagation from `-mcpu`, mnemonic encoding, and canonical printer handling of case-insensitive type suffixes.
- Risks: broad CPU list makes the test sensitive to any future CPU feature-table edits.
- Study notes: useful map of which microarchitectures expose `dotprod` by default.
