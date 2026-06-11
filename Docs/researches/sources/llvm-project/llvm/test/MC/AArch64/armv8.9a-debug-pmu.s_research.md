# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-debug-pmu.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-debug-pmu.s`
Large MC regression for AArch64 debug/PMU/sysreg surface: `DBGBVR*`, `DBGBCR*`, `DBGWVR*`, `DBGWCR*`, `MDSELR_EL1`, many `PM*` save/restore registers, `SPM*` registers, `TRCITE*`, `trcit`, and `PMSDSFR_EL1`. It depends on `llvm-mc`, `llvm-objdump`, `FileCheck`, and many `-mattr` combinations (`+ite`, version aliases, feature removal) to verify encoding, alias printing, and negative diagnostics; key risk is table drift between parser/printer/feature gating because unsupported cases deliberately fall back to raw `S<op>` sysreg names or generic `sys`.
