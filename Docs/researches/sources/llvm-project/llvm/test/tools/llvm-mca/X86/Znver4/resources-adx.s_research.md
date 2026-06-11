# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-adx.s

Source group: `group-007172-35de0162128f`
Grouped report: `Docs/researches/groups/group-007172-35de0162128f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-adx.s`

Purpose: instruction-table coverage for Zen 4 ADX instructions, validating `adcx` and `adox` resource/latency modeling for 32-bit and 64-bit, register and memory forms.

Important symbols/configuration:
- `RUN:` uses `llvm-mca -instruction-tables`, so this file checks static per-instruction properties rather than a full pipeline timeline.
- Covered mnemonics:
  - `adcx{l,q}` with register and memory source
  - `adox{l,q}` with register and memory source
- Register forms: latency `1`, throughput `1.00`.
- Memory forms: latency `5`, throughput `1.00`, `MayLoad`.

Dependencies/integration role:
- Depends on Zen 4 scheduling tables for ADX and on the instruction-table printer.
- Acts as low-level backend validation that ADX forms are wired to the expected execution resources.

Visible study notes:
- All eight forms are `1` uOp in the model.
- Register forms show pure integer execution pressure, distributed across `Zn4ALU0..3`.
- Memory forms add evenly split `AGU`, `LSU`, and `Load` pressure on top of the same ALU demand.
- `adcx` and `adox` are intentionally symmetric here; the file checks that both families map identically.

Risks:
- The ALU pressure presentation is group-based and may look counterintuitive if read as literal consumption of all four ALUs simultaneously; it reflects `llvm-mca` resource accounting, not a standalone ISA fact.
- Since there is no timeline run, this file will not catch dynamic hazards involving flag dependencies between chained ADX instructions.
