# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-adx.s

Source group: `group-007116-dc4700db7077`
Grouped report: `Docs/researches/groups/group-007116-dc4700db7077_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-adx.s`
- Purpose: verifies Ice Lake Server instruction-table modeling for ADX carry-chain instructions `adcx` and `adox` in 32-bit/64-bit and register/memory forms.
- Key configuration: single `RUN:` uses `llvm-mca ... -instruction-tables`; FileCheck validates both instruction info and resource pressure.
- Important symbols/data: eight instructions total, covering `adcx[l|q]` and `adox[l|q]`; register forms are `1` uOp, latency `1`, throughput `0.50`, while memory forms are `2` uOps, latency `6`, throughput `0.50`, and marked `MayLoad`.
- Dependencies/integration: depends on `llvm-mca`’s Ice Lake Server scheduling model and FileCheck output formatting; acts as a narrow regression for ADX resource mapping.
- Visible resource model: register forms use execution resources on `ICXPort0` and `ICXPort6`; memory forms add load pressure on `ICXPort2` and `ICXPort3`.
- Risks: small numeric changes in port mapping or latency would fail the test; because both `adcx` and `adox` are expected to look identical here, this also guards against accidental divergence in the model.
- Study notes: this file is compact and useful for understanding the test idiom used by the larger ISA coverage files.
