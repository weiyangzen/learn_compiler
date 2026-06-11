# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/srsra-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srsra-diagnostics.s`
Negative parser test for `srsra`, validating width-specific immediate ranges, width matching, and predicated `movprfx` incompatibility. Unlike predicated `srshr`, this form is non-predicated and accumulative, so the file mainly guards immediate parsing and sequencing behavior.
