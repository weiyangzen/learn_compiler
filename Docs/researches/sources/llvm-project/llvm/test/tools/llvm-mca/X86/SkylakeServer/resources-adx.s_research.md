# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-adx.s

Source group: `group-007147-4bcda01237f9`
Grouped report: `Docs/researches/groups/group-007147-4bcda01237f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-adx.s`
- Purpose: focused Skylake server regression for ADX carry-chain instructions `adcx` and `adox` in register and memory forms, 32-bit and 64-bit.
- Important configuration: `llvm-mca ... -mcpu=skylake-avx512 -instruction-tables`. Checks show reg-reg forms as 1 uop / latency 1 / throughput 0.50, with memory forms adding one load uop and port 2/3 pressure.
- Dependencies/integration: validates SKX scheduling entries for the ADX extension specifically; useful because `adcx`/`adox` are distinct from ordinary `adc`/`sbb` carry semantics.
- Risks: narrow coverage means it only guards basic forms; if flag-dependence handling changed without affecting these table values, this file would not catch it. Still, it is a precise tripwire for resource-model regressions.
- Study notes: visible data says `adcx` and `adox` are modeled identically on SKX in both widths and operand forms, which is an important expectation for bigint/carry-chain performance analysis.
