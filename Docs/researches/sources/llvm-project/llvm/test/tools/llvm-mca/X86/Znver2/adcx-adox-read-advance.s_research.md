# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/adcx-adox-read-advance.s

Source group: `group-007158-7cfb4bc1d26b`
Grouped report: `Docs/researches/groups/group-007158-7cfb4bc1d26b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/adcx-adox-read-advance.s`
- Purpose: a Zen 2 regression for PR51494, specifically “missing read-advance for the implicit read of `EFLAGS`” on `adcx` and `adox`.
- Important content: the file uses two `LLVM-MCA-BEGIN/END` regions so `adcx (%rdi), %rcx` and `adox (%rdi), %rcx` are analyzed independently. Each region runs for two iterations with timeline output.
- Dependencies/configuration: `RUN` switches to `-mcpu=znver2 -timeline -iterations=2`. The checks expect identical modeling for both instructions: `2` uOps, latency `5`, throughput `0.33`, load-only memory operand, and resource pressure split across `Zn2AGU1/2` and `Zn2ALU2/3`.
- Integration role: this is a targeted scheduler regression test, not a broad coverage file. It exists to prove that the implicit flags dependency for `ADCX/ADOX` is scheduled with the intended read-advance on Zen 2.
- Risks/study notes: because each region has only one instruction, the timeline is the main evidence. If implicit-flag handling regresses, cycle count, ready-queue wait, or overlap between the two iterations would shift quickly.
