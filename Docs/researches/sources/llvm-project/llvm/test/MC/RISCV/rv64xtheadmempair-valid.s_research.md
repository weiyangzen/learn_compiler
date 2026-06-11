# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmempair-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmempair-valid.s`
Positive RV64 coverage for paired T-Head memory instructions, verifying legal combinations of offsets and required constant width selectors. Its integration role is narrow but ABI/tooling-relevant because paired loads/stores have bespoke encoding fields and overlap restrictions.
