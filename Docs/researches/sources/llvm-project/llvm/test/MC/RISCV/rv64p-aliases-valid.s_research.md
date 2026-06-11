# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64p-aliases-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64p-aliases-valid.s`
Alias-focused test for the experimental packed-SIMD `P` extension on RV64, comparing `-M no-aliases` output against alias-enabled output and objdump. Important symbols are alias spellings like `pmv.*`, `pneg.*`, `pabs.*`, `pmseqz.*`, `pmsnez.*`, `pwcvt*`, `pncvt*`, and `li` expansions into `pli/plui`; integration-wise it verifies assembler/disassembler canonicalization, with main risk being that semantics are not checked beyond spelling/selected constants.
