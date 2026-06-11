# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-cmpxchg.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-cmpxchg.s`
- Purpose: tests heavy atomic compare-exchange instructions `cmpxchg8b` and `cmpxchg16b`, with and without `lock`.
- Important content: `cmpxchg8b` is checked at 16 uOps / latency 25, `cmpxchg16b` at 22 uOps / latency 32; locked and unlocked forms are modeled identically in the checked tables, both with load and store flags.
- Integration/risk/study: this is a high-value scheduler regression because these instructions stress atomic memory semantics and microcode-like behavior. The equality between locked and unlocked forms is notable and worth rechecking if the backend later models explicit lock-prefix costs separately.
