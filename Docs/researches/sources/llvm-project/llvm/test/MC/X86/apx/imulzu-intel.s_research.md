# Research: sources/llvm-project/llvm/test/MC/X86/apx/imulzu-intel.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/imulzu-intel.s`
Intel-syntax mirror of the `imulzu` coverage, using `-x86-asm-syntax=intel -output-asm-variant=1` to check canonical printed form `imulzu dst, src, imm`. It is mainly a syntax-normalization companion to the AT&T test; risk is that it checks bytes and printing, but not rejection paths or relocations.
