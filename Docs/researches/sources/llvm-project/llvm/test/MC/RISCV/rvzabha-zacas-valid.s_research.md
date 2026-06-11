# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzabha-zacas-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzabha-zacas-valid.s`
Purpose: Positive coverage for byte/halfword compare-and-swap when `Zabha` is combined with `Zacas`, plus negative gating when `Zacas` is absent.
Important symbols/configuration: Requires `+a,+zabha,+zacas` for success; tests `amocas.b/h` with and without explicit `0(offset)`, zero-register cases, and AQ/RL suffixes.
Dependencies/integration: Documents that `Zabha` supplies widths while `Zacas` supplies CAS semantics; both are required.
Risks/study notes: Good example of cross-extension composition. Missing-`Zacas` diagnostics are part of the contract.
