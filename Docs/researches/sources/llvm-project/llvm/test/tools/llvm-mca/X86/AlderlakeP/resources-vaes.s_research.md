# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-vaes.s

Source group: `group-007084-2bd3853b7e99`
Grouped report: `Docs/researches/groups/group-007084-2bd3853b7e99_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-vaes.s`
Purpose: compact regression test for Alder Lake VAES scheduling/resource data on 256-bit YMM forms.

Important symbols/configuration: the file uses the same `llvm-mca`/`FileCheck` pattern, but only covers four instructions: `vaesdec`, `vaesdeclast`, `vaesenc`, `vaesenclast`, each in register and memory-source form.

Dependencies/integration role: this validates LLVM’s AVX-encoded AES instruction model for Alder Lake and ensures all four round variants share the same cost structure. Memory-source forms verify the added load pressure on ports 2/3/10 without changing the core compute footprint.

Risks: coverage is intentionally narrow, so it only protects the YMM register-vs-memory behavior for these four mnemonics. Changes affecting XMM/ZMM VAES forms or mixed-width handling would not be caught here. Because all checked values are identical across the four mnemonics, accidental over-sharing in the model could pass unless one variant truly diverges architecturally later.

Study notes: this is a good reference for how LLVM models vector crypto instructions on Alder Lake: `1` uop register form, `5` latency, `0.50` reciprocal throughput, with memory forms adding exactly one load-side uop.
