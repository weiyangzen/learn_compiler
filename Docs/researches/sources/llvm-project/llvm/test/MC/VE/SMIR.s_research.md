# Research: sources/llvm-project/llvm/test/MC/VE/SMIR.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/SMIR.s`
Large system-register name mapping test for `smir`, validating numeric and symbolic aliases like `%usrcc`, `%psw`, `%sar`, `%pmmr`, `%pmcr*`, `%pmc*`. Dependencies are VE special-register name tables and encoder field mapping; integration role is important because these names are ABI/toolchain-visible. Study note: this file is primarily about alias normalization, not instruction diversity.
