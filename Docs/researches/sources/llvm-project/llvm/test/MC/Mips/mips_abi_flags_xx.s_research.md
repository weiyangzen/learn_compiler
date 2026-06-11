# Research: sources/llvm-project/llvm/test/MC/Mips/mips_abi_flags_xx.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips_abi_flags_xx.s`
- Purpose/coverage: checks that `.module fp=xx` is re-emitted in assembly and encoded into `.MIPS.abiflags`, with expected ISA/FP ABI/GPR/CPR sizes varying by command-line CPU/triple combinations.
- Notes: Depends on `llvm-readobj -A` plus section dumping, so it validates both metadata presence and decoded semantic fields. It is ABI-surface coverage rather than instruction coverage, and the `FIXME` notes show GNU attributes are still missing from this path.
