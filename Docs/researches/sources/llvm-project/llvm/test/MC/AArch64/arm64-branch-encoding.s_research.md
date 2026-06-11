# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-branch-encoding.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-branch-encoding.s`
- Purpose: broad encoding/fixup test for AArch64 branching and exception-generation instructions.
- Important symbols/configuration: `foo:` and `L1:` labels; covers `ret/br/blr/bl/b.cond/cbz/cbnz/tbz/tbnz`, immediate range edge cases, `brk/hlt/hvc/smc/svc/dcps*`, and labels that collide with mnemonic-like names (`lsl`, `lsr`, `uxth`).
- Dependencies/integration role: validates PC-relative fixup kinds (`call26`, `branch26`, `branch19`), immediate encoding boundaries, condition-name normalization (`cs`->`hs`, `cc`->`lo`), and symbol parsing robustness.
- Risks: mixed fixup and fully resolved immediate cases can be brittle if printer formatting changes; no negative diagnostics here for out-of-range branches.
- Study notes: especially valuable for seeing the exact fixup kind chosen by each branch family and for confirming accepted condition-code aliases.
