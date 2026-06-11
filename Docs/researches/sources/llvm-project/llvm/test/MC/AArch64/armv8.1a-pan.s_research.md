# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-pan.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-pan.s`
- Purpose: tests PAN system register access in Armv8.1-A, both immediate-form `msr` and register `msr/mrs`.
- Important symbols/configuration: gated by `-mattr=+v8.1a` and also accepted with `+v8r`; checks exact encodings for `msr pan, #0/#1`, `msr pan, x5`, `mrs x13, pan`.
- Dependencies: system-register table must expose `PAN`; pstate-immediate validation must enforce `[0,15]`; destination for `mrs` must be `x` register.
- Integration role: verifies assembler distinguishes pstate-immediate vs general register form and emits correct diagnostics for bad immediates / wrong register class.
- Risks: error text here says “immediate must be an integer in range [0, 15]” even for `msr pan, w0`, so parser behavior is slightly non-obvious and could regress.
- Study notes: PAN is treated like a pstate field for immediate writes but also supports system-register read/write via `x` registers.
