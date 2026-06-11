# Research: sources/llvm-project/llvm/test/tools/llvm-tli-checker/ps4-tli-check.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-tli-checker/ps4-tli-check.yaml`
Purpose: large synthetic SDK surface for PS4/PS5 TLI validation, discrepancy reporting, summary counts, and `--dump-tli`. Important configuration is parameterized generation of either `_ZdaPv` or `_ZdaPvj`, `ET_REL` vs `ET_DYN`, and many exported libc/libc++ symbols; undefined `memcpy_chk` demonstrates ignored undefineds. Dependencies are `yaml2obj` and stable TLI availability tables for the target triples. Integration role is broad coverage of checker accounting/reporting; risk is high brittleness because exact symbol counts are asserted.
