# Research: sources/llvm-project/llvm/test/MC/RISCV/xsifive-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsifive-invalid.s`
Negative tests for SiFive cache-management and cease instructions. It validates operand-type rejection for register-taking cache ops when given immediates, feature gating for `sf.cflush.d.l1`/`sf.cdiscard.d.l1`/`sf.cease`, and no-extra-operands enforcement for `sf.cease`. Integration role is parser + feature diagnostics for several unrelated SiFive custom ops bundled by feature flags. Risk: since two cache instructions and one control instruction use separate feature bits, matcher wiring mistakes are plausible. Study note: the default no-operand form of `sf.cflush.d.l1`/`sf.cdiscard.d.l1` is covered as valid aliases in the companion file.
