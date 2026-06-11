# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-adx.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-adx.s`
- Purpose: Broadwell-specific instruction-table test for ADX carry-chain instructions `adcx` and `adox`.
- Important configuration: `-mcpu=broadwell -instruction-tables`; unlike the rest of the group, this targets Broadwell resource names (`BWPort*`) instead of BdVer2.
- Important symbols/data: register forms are 1 uop / latency 1 / throughput 0.50; memory forms are 2 uops / latency 6 / same throughput, with extra pressure on load ports 2/3 while all variants use ports 0 and 6.
- Dependencies/integration: validates Intel Broadwell scheduling data for ADX instructions and ensures memory forms decompose into ALU + load behavior as expected.
- Risks/study notes: this file sits outside the BdVer2 cluster, so it is a useful contrast in resource nomenclature and port modeling; failures here likely come from a different scheduling backend than the AMD tests above.
