# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umopa-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umopa-diagnostics.s`
Negative test for `umopa` parser diagnostics. It targets invalid ZA tile numbers, predicate forms (`p0/z`, `p15/m`), and suffix mismatches such as `za0.d` or mixed `z0.s`/`z0.d`, with `FileCheck` verifying exact error text and source echoing. Integration-wise this is assembler validation coverage rather than encoding coverage. Study note: the file makes visible that `umopa` expects `za[0-3].s`, restricted predicates `p0..p7`, and width-consistent source vectors.
